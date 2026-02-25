| Command              | Supported models                     | Syntax                                                                                  |
|----------------------|--------------------------------------|-----------------------------------------------------------------------------------------|
| [AUXIO](/AUXIO)               | BS2p                                 | **AUXIO**                                                                               |
| BRANCH²              | All                                  | **BRANCH** Offset, [Address1, Address2, ...AddressN]                                    |
| BUTTON               | All                                  | **BUTTON** Pin, Downstate, Delay, Rate, Workspace, TargetState, Address                 |
| COMPARE              | BS2px                                | **COMPARE** Mode, Result                                                                |
| CONFIGPIN            | BS2px                                | **CONFIGPIN** Mode, PinMask                                                             |
| COUNT                | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **COUNT** Pin, Duration, Variable                                                       |
| DATA                 | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | {Symbol} **DATA** DataItem {, DataItem, ...}                                            |
| DEBUG                | All                                  | **DEBUG** OutputData {, OutputData}                                                     |
| DEBUGIN²·⁵           | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **DEBUGIN** InputData                                                                   |
| DO...LOOP²·⁵         | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **DO** {**WHILE\| UNTIL**Condition(s) }  ... **LOOP** {**UNTIL \| WHILE**Condition(s) } |
| DTMFOUT              | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **DTMFOUT** Pin, {OnTime, OffTime,} [Tone {, Tone, ...}]                                |
| EEPROM               | BS1                                  | **EEPROM** {Location,} (DataItem {, DataItem, ...})                                     |
| END                  | All                                  | **END**                                                                                 |
| EXIT²·⁵              | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **EXIT**                                                                                |
| FOR...NEXT           | All                                  | **FOR** Counter = StartValue **TO** EndValue {**STEP** StepValue} ...  **NEXT**         |
| FREQOUT              | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px | **FREQOUT** Pin, Duration, Freq1 {, Freq2 }                                             |
| GET                  | BS2e, BS2sx, BS2p, BS2pe, BS2px      | **GET** Location, {Word²·⁵} Variable {, ...}²·⁵                                         |
| GOSUB                | All                                  | **GOSUB** Address                                                                       |
| GOTO                 | All                                  | **GOTO** Address                                                                        |
| HIGH                 | All                                  | **HIGH** Pin                                                                            |
| I2CIN                | BS2p, BS2pe, BS2px                   | **I2CIN** Pin, SlaveID, {Address {\LowAddress},} [InputData]                            |
| I2COUT               | BS2p, BS2pe, BS2px                   | **I2COUT** Pin, SlaveID, {Address {\LowAddress},} [OutputData]                          |
| IF...THEN            | All                                  | **IF** >Condition **THEN** Address                                                      |
| IF...THEN...ELSE²·⁵† | BS2, BS2e, BS2sx, BS2p, BS2pe, BS2px |                                                                                         |
| INPUT                | All                                  | **INPUT** Pin                                                                           |
| IOTERM‡              | BS2p                                 | **IOTERM** Port                                                                         |
| LCDCMD               | BS2p, BS2pe, BS2px                   | **LCDCMD** Pin, Command                                                                 |
| LCDIN                | BS2p, BS2pe, BS2px                   | **LCDIN** Pin, Command, [InputData]                                                     |
| LCDOUT               | BS2p, BS2pe, BS2px                   | **LCDOUT** Pin, Command, [OutputData]                                                   |