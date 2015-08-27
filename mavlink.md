The Mav2GoPro mavlink protocol

This page will explain how to send commands to the GoPro or receive status information from the GoPro using the mavlink protocol.

Heartbeat:   Mav2GoPro will emit a heartbeat every 2s
Full status: Mav2GoPro will push full GoPro status (battery, photos, modes, sizes etc ect) every 8s

The most important message is MAVLINK_MSG_ID_GOPRO_SET_REQUEST

Example command structure that the flightcontroller can use to send commands to the mav2gopro

`void mavlinkSendCameraCMD(uint8_t goproCmd, uint8_t goproCmdVAL) {`
    `mavlink_msg_gopro_set_request_send(MAVLINK_COMM_0, MAV_TYPE_GIMBAL, 72, goproCmd, goproCmdVAL) ;`
`} `

the goproCMD contains the actual (enum) command, and the goproCmdVAL the action.

***

**Press shutter command example**
void mavlinkSendCameraCMD(GOPRO_COMMAND_SHUTTER, GOPRO_SHUT_REC);

Possible commands and actions are available in the enum_gopro.h file that is included.

***

**AutoQuad mavlink integration**
Example in the autoquad mavlink handler, in this example the heartbeat signal FROM the Mav2GoPro is
handled and several pointers are set to indicate the various GoPro information available

`		case MAVLINK_MSG_ID_HEARTBEAT:`
		`break;`

                `case MAVLINK_MSG_ID_GOPRO_HEARTBEAT:`
                    `goproData.lastHeartBeatReceived = timerMicros();`
                    `if (!goproData.goproAdaptFound)`
                      `AQ_NOTICE("GoPro wifi adapter found.");`
                    `goproData.goproAdaptFound = 1; // the ESP8266 announced itself`
                    `goproData.goproStatus = mavlink_msg_gopro_heartbeat_get_status(&msg);`
 
                    `switch (goproData.goproStatus){`
                    `case GOPRO_HEARTBEAT_STATUS_DISCONNECTED:`
                      `goproData.goproFound = 0; // the ESP8266 announced itself, but GoPro WIFI is not available`
                      `goproData.goproActive = 0;`
                      `goproData.goproRec = 0;`
                    `break;`
                    `case GOPRO_HEARTBEAT_STATUS_CONNECTED_POWER_OFF:`
                      `if (!goproData.goproFound)`
                        `AQ_NOTICE("GoPro camera found.");`
                      `goproData.goproFound = 1; // ESP8266 found and GoPro attached but powered off`
                      `goproData.goproActive = 0;`
                      `goproData.goproRec = 0;`
                    `break;`
                    `case GOPRO_HEARTBEAT_STATUS_CONNECTED_POWER_ON:`
                      `goproData.goproFound = 1;`
                      `goproData.goproActive = 1;`
                      `goproData.goproRec = 0;`
                    `break;`
                    `case GOPRO_HEARTBEAT_STATUS_RECORDING:`
                      `goproData.goproFound = 1;`
                      `goproData.goproActive = 1;`
                      `goproData.goproRec = 1;`
                    `break;`
                    `}`
                    
                `break;`
                `case MAVLINK_MSG_ID_GOPRO_STATUS:`
                  `goproData.goproMode=mavlink_msg_gopro_status_get_mode(&msg);`
                  `goproData.goproVSize=mavlink_msg_gopro_status_get_video_size(&msg);`
                  `goproData.goproVFPS=mavlink_msg_gopro_status_get_video_fps(&msg);`
                  `goproData.goproVFOV=mavlink_msg_gopro_status_get_video_fov(&msg);`
                  `goproData.goproBatt=mavlink_msg_gopro_status_get_battery(&msg);`
                  `goproData.goproRec_min=mavlink_msg_gopro_status_get_rec_min(&msg);`
                  `goproData.goproRec_sec=mavlink_msg_gopro_status_get_rec_sec(&msg);`
                  `goproData.goproPhoto_num=mavlink_msg_gopro_status_get_photo_num(&msg);`
                  `goproData.goproVideo_num=mavlink_msg_gopro_status_get_video_num(&msg);`
                  `goproData.goproVer=mavlink_msg_gopro_status_get_gpversion(&msg);`
                `break;`

                `default:`
		    `// Do nothing`
                `break;`
	    `}`
	`}`
..... lots to do..