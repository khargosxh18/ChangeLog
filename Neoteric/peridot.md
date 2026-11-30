NeotericOS | POCO F6 / Redmi Turbo 3 (peridot)

Device Changelog:
• Initial NeotericOS (CLO-based) bringup on OS3.0.303.0.WNPMIXM blobs
• Enabled 64-bit mediaserver and built libvmmem from source
• Switched to full OSS display stack (dropped prebuilt displayfeature & citsensorservice)
• Fixed 10x panel dimension DPI scaling in apps like Camera
• Disabled SurfaceFlinger clear_slots_with_set_layer_buffer
• Integrated QSH ALS sensor wrapper with calibration and CWB capture
• Added display-brightness & screen-content leakage compensation, lux smoothing, and transition hold
• Raised ambient light horizon, added backlight fallback, and fixed sensor-notifier HIDL crash
• Migrated BT, Audio, AV, Telephony, WFD, USB, WLAN, Thermal, ServiceTracker, Alarm, and Overlay to common QTI components
• Switched GNSS to OSS QTI component with stock gps.conf & izat.conf overrides
• Migrated to QTI PowerHAL with custom peridot ModeExt hooks and DT2W support
• Added automatic thermal sconfig switching on GAME and DISPLAY_INACTIVE modes
• Fixed PowerProfileTileService overwriting the live thermal sconfig
• Switched to QTI PerfHAL (sun variant) with stock SM8635 perf, LM, and PowerOpt configs
• Pinned patched SM8750 poweropt & jankrescue blobs with fixed DRM CRTC sysfs paths
• Enabled WLC, QAPE, QGPE, Standby/Game/Camera PowerOpt, and sched-penalty.ko (disabled LightningLaunches)
• Adapted thermalbreakboostconfig for 3-cluster SM8635
• Tuned SM8635 CPU boost min-freqs to CoreMark/OPP efficiency knees (Little 1478 / Big 2361 / Prime 2457 MHz)
• Switched CPU max-freq boosts to msm_performance to stop clocks sticking low after thermal throttling
• Raised GPU min frequency to 633 MHz for EXPENSIVE_RENDERING (QS drag jank 2.60% -> 0.79%)
• Tuned WALT early upmigrate & min CPU frequencies, capped dex2oat, and dropped workqueue cpumask
• Shipped custom-tuned thermal configs
• Kept mi_thermald running and simplified the charging loop
• Restored Lineage Health HAL
• Switched to LunarisDolby
• Replaced Parts GameBar with standalone GameBar v16.0.0 and overlay
• Silenced high-frequency SessionAlsaPcm::write log spam in libar-pal
• Added Duck RKP HAL and restored AIDL IR HAL support
• Granted WAKE_ALARM capability to NXP StrongBox KeyMint HAL
• Exposed liboemcrypto to APEX via vendor linker config
• Addressed enforcing SELinux denials across QTI PerfHAL, PowerHAL, IR, TEE, fsck, qspmsvc, and vendor HALs
• And Many More Changes

Kernel Changelog:
• Upstreamed kernel to 6.1.182 (synced with latest LineageOS)
• Reverted broken PM sleep completion commit to fix screen-off blackout / suspend hang
• Imported sched-penalty module wired into WALT for QTI PerfHAL SAGT support
• Reapplied DRM valid clones check for OSS display composer
• Fixed QRTR TX flow use-after-free on remoteproc removal
• Prevented arm-smmu kernel panic
• Imported Xiaomi panel_info support in kernel and display drivers
• Reverted panel physical dimension downscaling for OSS display DPI precision
• Bumped minimal display brightness to 8
• Silenced spammy audio-kernel logging and disabled qcacld WLAN wakelock logging


Credits:
• AdarshGrewal for base tree, OSS display & ALS/CWB work
• Guidix for ALS brightness/content tuning & sensor-notifier fix
• dianlujitao for the QSH sensors wrapper
• kenway214 for GameBar v16.0.0 integration & overlay
• Cosmin Tanislav (Demon000) for IR HAL sepolicy
• Wang Han (aviraxp) for the Duck RKP HAL
• Michael Bestas for building libvmmem from source
• AndroidHQ254 for ro.hardware.chipname sepolicy
• All upstream AOSP, CLO & LineageOS contributors
