# MultiCamPointCloud-XR
Multiple-Camera-Based Real-Time Telepresence Technology

# LUMOS: Lightweight Uninterrupted Multi‑camera Online Stream fusion for XR Telepresence
## 📥 Quick Download
**Pre-built executable package (Windows):**
[![Download LUMOS v0.1](https://img.shields.io/badge/Download-LUMOS_v0.1-blue)](https://github.com/vilab-sct/MultiCamPointCloud-XR/releases/tag/v0.1)
> If the badge link fails, use direct URL:
> https://github.com/vilab-sct/MultiCamPointCloud-XR/releases/tag/v0.1
>
> **Previous version:** https://github.com/vilab-sct/MultiCamPointCloud-2D
> 

LUMOS reconstructs scenes in real time from multi-camera captures and enables users to remotely observe the scene immersively via a XR headset. Target applications include remote immersive touring, telemedicine, and remote robotic teleoperation.
The system takes multiple RGBD streams captured from n different viewpoints (Theoretically, LUMOS supports any number of cameras.) of the same scene as input and delivers real-time (30-60 fps) remote visualization through a XR headset.



https://github.com/user-attachments/assets/1909325b-9f7d-44cc-ada5-f1cf5df32fb1


https://github.com/user-attachments/assets/8d443911-1518-4f36-a8cb-ccbf5c412b96



## Hardware Requirements
- Multiple Intel RealSense cameras (D455 depth cameras used for development)
- One PCVR headset (Meta Quest 3 used for development)
- Windows PC with NVIDIA GPU (RTX 2060 or higher; RTX 3060+ recommended)
> Linux performance has not been evaluated.

### Pre-run Checklist
- [ ] All RealSense cameras are detected in RealSense Viewer
- [ ] NVIDIA GPU driver is installed and working
- [ ] The companion APK (`LUMOS.apk`) is installed on the Meta Quest 3.
- [ ] PC and Quest 3 are on the same local area network
- [ ] Version 11 Python is pre-installed on the PC.

### Package Structure (After unzipping LUMOS.zip)
- `pointcloudserver/` : Python point cloud computation server folder
- `VR_server.exe` : VR visualization executable
- `LUMOS.apk` : Headset-side application for Meta Quest 3
- `extrinsics_multi.json` : Example multi-camera extrinsic configuration file

## Usage Instructions
1. Connect all RealSense cameras to the PC via USB 3.0 and confirm that the cameras operate correctly.
2. Install NVIDIA GPU drivers and Python 3.11 on the host machine in advance.
3. Install the Headset App：Install the provided `LUMOS.apk` on the Meta Quest 3 headset.
4. Launch the point cloud computation server (`pointcloudserver`):

   a. Extrinsic Calibration Setup: We recommend setting up the VGGT environment for automatic multi-camera extrinsic estimation. LUMOS can still run without VGGT, but you must provide multi-camera extrinsics manually. Refer to `extrinsics_multi.json` in the project directory for the required format.

   b. Run the Code: Activate your Python environment, navigate into the `pointcloudserver` folder, and run `python main.py`. Install missing dependencies (Open3D, GPU-enabled PyTorch, OpenCV, etc.) following the error prompts.

   c. After startup, the GUI will appear. If the VGGT environment is available, click the **VGGT process** button to perform initial extrinsic estimation. VGGT estimation results are approximate; use keyboard shortcuts to manually fine-tune extrinsics afterward. If you already have an extrinsic file, click the **Load extrinsic file** button to load parameters and align point clouds.

   d. Once extrinsics are properly aligned, click the **ENABLE_IPC_OUTPUT** button. The point cloud server GUI will pause and start streaming point cloud data to the VR server (this is expected behavior, not a crash).

5. After completing step 4, start the VR server executable (`VR_server.exe`).
The VR server window corresponds to the direct viewport of the VR headset. Use keyboard inputs to adjust the point cloud position so the scene displays correctly inside VR.
6. Put on the Meta Quest 3 headset and launch the LUMOS application. You should now be able to view the multi-camera remote scene in real time.

## Troubleshooting
- No point cloud displayed in VR: Double-check extrinsic calibration and confirm `pointcloudserver` successfully enables VR output.
- Camera frame drops: Use native USB 3.0 ports. Avoid passive USB hubs when connecting multiple cameras.


## Notes
The current LUMOS implementation supports telepresence only within a local area network. The Quest 3 headset must reside on the same LAN as the host PC. Public network version is under development.

## Copyright
Copyright © All Rights Reserved. No reproduction, redistribution, modification or commercial use of any part of this project is permitted without written authorization.
