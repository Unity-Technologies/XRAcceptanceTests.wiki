**Purpose**: XRDevice contains details about the state of the active XR device, such as a headset, phone, or other device.  XRSettings allows access to the global XR settings used for the player and editor.  

**Test Setup**:  Properties of XRDevice and XRSettings are queried at runtime to verify correct functionality. 

**Test Method**: Read the text display and verify that all settings match the expected output for the device.

**Expected Results**:
* _XRDevice.isPresent_: True as long as a device is connected and in a good state.
* _XRDevice.model_: Matches the connected device model.
* _XRDevice.refreshRate_: The expected refresh rate of the device, note that this will be 0 if the device does not report refresh rate.
* _XRDevice.userPresence_: Indicates whether the user is interacting with the device.  This is hardware specific and some devices may not track user presence.
* _XRDevice.fovZoomFactor_: A scaling factor applied to the field of view and should be 1 for this test.
* _XRSettings.eyeTextureHeight_: Identical to the device’s resolution height.
* _XRSettings.eyeTextureWidth_: Identical to the device’s resolution width.
* _XRSettings.eyeTextureResolutionScale_: A scaling factor applied to the eye texture resolution and should be 1 for this test.
* _XRSettings.isDeviceActive_: True if the device is connected and receiving input.
* _XRSettings.loadedDeviceName_: This should match the name of the device.
* _XRSettings.occlusionMaskScale_: A scale applied to the occlusion mesh.  This should be 1.
* _XRSettings.renderViewportScale_:  A scale applied to the viewport.  This should be 1.
* _XRSettings.supportedDevices_: This should contain a list of all SDKs that were included in this build.