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

**Press shutter command example**
void mavlinkSendCameraCMD(1, 1) 




..... lots to do..