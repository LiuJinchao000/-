
根据代码里的实现，ECUM 下电相关逻辑和兜底机制可以概括如下。

## ECUM 下电代码位置

### 1. 触发入口

**`IDRIVE/nodes/node_system_mng/node_system_mng_user.c`**（约 292–310 行）

在 `SYS_ST_SLEEP` 状态下，当 SOC 已停止或超时后，会发起 ECUM 下电请求：

```292:310:e:\DEV\IDRIVE\nodes\node_system_mng\node_system_mng_user.c
        case SYS_ST_SLEEP:
        {
            if ((SOC_ST_STOPPED != iros_node_system_mng_get_soc_state(SocHeartbeat_SOC_DEV_CHN_TDA4)) && (cur_timer <= h->timer + SYS_SHUTDOWN_TIMEOUT))
            {
                return;
            }
            SYSMNG_PRINTF("reset system now ...");
            static bool is_shutdown = false;
            if (!is_shutdown)
            {
                is_shutdown = true;
                ComM_RequestComMode(...);
                BswM_RequestMode(BSWM_CFG_USERID_MRP_ECUM_SHUTDOWN,1);
            }
            break;
        }
```

### 2. BswM → EcuM 调用链

- **`Project/RTA_BSW/src/BSW/BswM_PreCompile_and_PB_Variant/BswM_Cfg_AC.c`**
  - `AI_EcuM_SelectShutdownTarget`：`EcuM_SelectShutdownTarget(ECUM_SHUTDOWN_TARGET_OFF, 0)`
  - `AI_EcuM_GoDown`：`EcuM_GoDown(ECUM_GODOWN_VALID_CALLER)`

### 3. EcuM 下电主流程

- **`Project/RTA_BSW/src/BSW/EcuM/src/EcuM_Shutdown.c`**
  - `EcuM_GoDown()`：设置 GoDown 标志，进入 OFF_PREOS 阶段
  - `EcuM_Shutdown()`：OS 关闭后执行，调用 `EcuM_AL_SwitchOff()` 或 `EcuM_AL_Reset()`

- **`Project/OsShell/OsShell_Hooks_Cfg.c`**（约 275–282 行）

```275:282:e:\DEV\Project\OsShell\OsShell_Hooks_Cfg.c
NORETURN FUNC(void, OS_APPL_CODE) ShutdownHook(StatusType Error)
{
    (void)Error;
    /*this call will not return*/
    EcuM_Shutdown(); 
    /* you should never come to here*/
    while(1);
}
```

`ShutdownOS()` 被调用后，会进入 `ShutdownHook`，进而调用 `EcuM_Shutdown()`。

### 4. GoOff 阶段（下电前准备）

- **`Project/BSW/EcuM/EcuMGoOff.c`**
  - `EcuM_GoOff_1()`：`Dem_SetOperationCycleState(..., DEM_CYCLE_STATE_END)`，`NvM_Integration_WriteAll()`
  - `EcuM_GoOff_2()`：当前为空实现

---

## 兜底逻辑

**`Project/BSW/EcuM/EcuM_Callout.c`** 中的 `EcuM_AL_SwitchOff()`（约 240–257 行）：

```240:257:e:\DEV\Project\BSW\EcuM\EcuM_Callout.c
void EcuM_AL_SwitchOff(void )
{
    uint64 startTime = 0,endTime = 0;
    EcuM_IsALSwitchOffReached_b = TRUE;

    Dio_WriteChannel(DioConf_DioChannel_CAN00_STB, STD_LOW);
    Dio_WriteChannel(DioConf_DioChannel_CAN00_EN,  STD_HIGH);
    Dio_WriteChannel(DioConf_DioChannel_CAN01_02_03_STB, STD_HIGH);
    Dio_WriteChannel(DioConf_DioChannel_CAN12_13_STB,    STD_HIGH);

    startTime = SysTimeStm_Now();
    do
    {
      endTime = SysTimeStm_Now();
    }while( (endTime - startTime) < 1000000u);/*wait 10ms for ECU enter to sleep state , otherwise reset MCU*/
    SW_Reset_Req_App(Soft_Reset, 0u ,false, SW_NORMAL_RESET);
}
```

含义是：

1. 关闭 CAN 收发器相关通道（STB、EN 等）。
2. 等待约 10ms，给 ECU 进入 sleep 的时间。
3. 兜底：若 ECU 无法自行断电，则调用 `SW_Reset_Req_App(Soft_Reset, ...)` 做软复位。

这与 AUTOSAR 中 `EcuM_AL_SwitchOff` 的说明一致：若 ECU 不能自行断电，则用复位作为替代措施。

---

## 流程概览

```
node_system_mng (SYS_ST_SLEEP)
    → BswM_RequestMode(MRP_ECUM_SHUTDOWN)
        → EcuM_SelectShutdownTarget(OFF)
        → EcuM_GoDown()
            → EcuM_MainFunction 检测 GoDown 标志
                → EcuM_OnGoOffOne() → EcuM_GoOff_1() (Dem、NvM 等)
                → BswM_Deinit / SchM_Deinit
                → ShutdownOS()
                    → ShutdownHook()
                        → EcuM_Shutdown()
                            → EcuM_OnGoOffTwo() → EcuM_GoOff_2()
                            → EcuM_AL_SwitchOff()
                                → 关 CAN → 等 10ms → 软复位兜底
```

**总结**：ECUM 下电的最终兜底在 `EcuM_Callout.c` 的 `EcuM_AL_SwitchOff()` 中，通过 `SW_Reset_Req_App(Soft_Reset, ...)` 做 MCU 软复位，保证在无法物理断电时仍能可靠“下电”。# -
