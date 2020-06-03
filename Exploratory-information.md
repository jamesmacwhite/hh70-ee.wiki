### `dmesg`

```
[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Initializing cgroup subsys cpuacct
[    0.000000] Linux version 3.10.49 (kang.chen@TctSwd) (gcc version 4.8.1 (GCC) ) #1 PREEMPT Mon Oct 22 15:15:56 CST 2018
[    0.000000] CPU: ARMv7 Processor [410fc075] revision 5 (ARMv7), cr=10c53c7d
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    0.000000] Machine: Qualcomm Technologies, Inc. MSM 9640 (Flattened Device Tree), model: Qualcomm Technologies, Inc. MSM 9640 V2 MTP
[    0.000000] cma: Found peripheral1_region@0x81800000, memory base 0x81800000, size 100 MiB, limit 0xffffffff
[    0.000000] cma: Found peripheral2_region@0x87d00000, memory base 0x87d00000, size 3 MiB, limit 0xffffffff
[    0.000000] cma: Found audio_region@0, memory base 0x00000000, size 0 MiB, limit 0xffffffff
[    0.000000] cma: CMA: reserved 100 MiB at 0x81800000 for peripheral1_mem
[    0.000000] cma: CMA: reserved 3 MiB at 0x87d00000 for peripheral2_mem
[    0.000000] cma: CMA: reserved 4 MiB at 0x8fc00000 for audio_mem
[    0.000000] cma: CMA: reserved 16 MiB at 0x8ec00000 for default region
[    0.000000] Memory policy: ECC disabled, Data cache writeback
[    0.000000] On node 0 totalpages: 39168
[    0.000000] free_area_init_node: node 0, pgdat c0bb590c, node_mem_map c0d42000
[    0.000000]   Normal zone: 640 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 39168 pages, LIFO batch:7
[    0.000000] CPU: All CPU(s) started in SVC mode.
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0 
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 38528
[    0.000000] Kernel command line: noinitrd rw console=ttyHSL0,115200,n8 androidboot.hardware=qcom ehci-hcd.park=3 msm_rtb.filter=0x37 androidboot.serialno=9886cbba androidboot.authorized_kernel=true androidboot.baseband=msm rootfstype=ubifs rootflags=bulk_read root=ubi0:rootfs ubi.mtd=17
[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
[    0.000000] Memory: 120448K/156672K available (7657K kernel code, 851K rwdata, 3340K rodata, 335K init, 1354K bss, 36224K reserved, 0K highmem)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
[    0.000000]     vmalloc : 0xd0800000 - 0xff000000   ( 744 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
[    0.000000]       .text : 0xc0008000 - 0xc0ac5960   (10999 kB)
[    0.000000]       .init : 0xc0ac6000 - 0xc0b19c94   ( 336 kB)
[    0.000000]       .data : 0xc0b1a000 - 0xc0beecd8   ( 852 kB)
[    0.000000]        .bss : 0xc0beecd8 - 0xc0d4161c   (1355 kB)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000] NR_IRQS:16 nr_irqs:16 16
[    0.000000] kmemleak: Kernel memory leak detector disabled
[    0.000000] GIC CPU mask not found - kernel will fail to boot.
[    0.000000] GIC CPU mask not found - kernel will fail to boot.
[    0.000000] Architected mmio timer(s) running at 19.20MHz (virt).
[    0.000000] sched_clock: 56 bits at 19MHz, resolution 52ns, wraps every 3579139424256ns
[    0.000000] Switching to timer-based delay loop
[    0.000000] sched_clock: 32 bits at 19MHz, resolution 52ns, wraps every 223696213963ns
[    0.000000] Console: colour dummy device 80x30
[    0.000455] Calibrating delay loop (skipped), value calculated using timer frequency.. 38.40 BogoMIPS (lpj=192000)
[    0.000468] pid_max: default: 32768 minimum: 301
[    0.000704] Mount-cache hash table entries: 512
[    0.001271] Initializing cgroup subsys debug
[    0.001288] Initializing cgroup subsys freezer
[    0.001327] CPU: Testing write buffer coherency: ok
[    0.001707] Setting up static identity map for 0xc0747228 - 0xc0747280
[    0.013983] MSM Memory Dump base table set up
[    0.014042] MSM Memory Dump apps data table set up
[    0.022866] pinctrl core: initialized pinctrl subsystem
[    0.023193] regulator-dummy: no parameters
[    0.029936] NET: Registered protocol family 16
[    0.038225] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.048013] spmi_pmic_arb 200f000.qcom,spmi: missing property: qcom,pmic-arb-max-peripherals
[    0.048031] spmi_pmic_arb 200f000.qcom,spmi: PMIC Arb Version-2 0x20010000
[    0.048366] spmi_pmic_arb 200f000.qcom,spmi: missing property: qcom,pmic-arb-max-periph-interrupts
[    0.050565] msm_watchdog b017000.qcom,wdt: wdog absent resource not present
[    0.050841] msm_watchdog b017000.qcom,wdt: MSM Watchdog Initialized
[    0.055296] cma: Assigned CMA region at 81800000 to 4080000.qcom,mss device
[    0.058365] gpiochip_find_base: found new base at 924
[    0.058502] gpiochip_add: registered GPIOs 924 to 1023 on device: msm_tlmm_gpio
[    0.058831] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.058841] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.059088] msm_mpm_dev_probe(): Cannot get clk resource for XO
[    0.059113] platform 601d0.qcom,mpm: Driver mpm-v2 requests probe deferral
[    0.059369] smd_open() before smd_init()
[    0.059389] platform qcom,rpm-smd.21: Driver rpm-smd requests probe deferral
[    0.059743] msm-jtag-fuse a601c.jtagfuse: JTag Fuse initialized
[    0.061557] smd_channel_probe_now: allocation table not initialized
[    0.063968] i2c-msm-v2 78b7000.i2c: probing driver i2c-msm-v2
[    0.064034] i2c-msm-v2 78b7000.i2c: error on clk_get(core_clk):-517
[    0.064047] i2c-msm-v2 78b7000.i2c: error probe() failed with err:-517
[    0.064077] platform 78b7000.i2c: Driver i2c-msm-v2 requests probe deferral
[    0.065268] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,core-limit-temp. err=-22. KTM continues
[    0.065285] msm-thermal qcom,msm-thermal.24: probe_freq_mitigation:Failed reading node=/soc/qcom,msm-thermal, key=qcom,freq-mitigation-temp. err=-22. KTM continues
[    0.065300] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,rpm-phase-resource-type err=-22. KTM continues
[    0.065314] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,gfx-sensor-id. err=-22. KTM continues
[    0.065328] msm-thermal qcom,msm-thermal.24: probe_therm_reset:Failed reading node=/soc/qcom,msm-thermal, key=qcom,therm-reset-temp err=-22. KTM continues
[    0.065382] msm_thermal:msm_thermal_dev_probe Failed reading node=/soc/qcom,msm-thermal, key=qcom,freq-control-mask. err:-517
[    0.065403] platform qcom,msm-thermal.24: Driver msm-thermal requests probe deferral
[    0.066509] sps:sps is ready.
[    0.067026] platform b008018.qcom,a7pll: Driver msm-clock-controller requests probe deferral
[    0.067155] platform 1800000.qcom,gcc: Driver msm-clock-controller requests probe deferral
[    0.067555] platform b010008.qcom,clock-a7: Driver clock-a7 requests probe deferral
[    0.068027] msm_mpm_dev_probe(): Cannot get clk resource for XO
[    0.068052] platform 601d0.qcom,mpm: Driver mpm-v2 requests probe deferral
[    0.069116] 9635_s1: 700 <--> 1100 mV at 700 mV normal idle 
[    0.069794] 9635_s2: 1250 mV normal idle 
[    0.070398] 9635_s3: 1025 mV normal idle 
[    0.070961] 9635_s4: 1850 mV normal idle 
[    0.071538] 9635_s5_level: 0 <--> 0 mV normal idle 
[    0.071943] 9635_s5_level_ao: 0 <--> 0 mV normal idle 
[    0.072349] 9635_s5_floor_level: 0 <--> 0 mV normal idle 
[    0.072877] 9635_l1: 1225 <--> 1250 mV at 1225 mV normal idle 
[    0.073416] 9635_l2: 1200 mV normal idle 
[    0.073978] 9635_l3: 1000 mV normal idle 
[    0.074527] 9635_l4: 1000 mV normal idle 
[    0.075067] 9635_l5: 1800 mV normal idle 
[    0.075634] 9635_l6: 1800 mV normal idle 
[    0.076200] 9635_l7: 1800 mV normal idle 
[    0.076759] 9635_l8: 1800 mV normal idle 
[    0.077314] 9635_l9_level: 0 <--> 0 mV normal idle 
[    0.077867] 9635_l10: 3200 mV normal idle 
[    0.078477] 9635_l11: 1800 <--> 2850 mV at 1800 mV normal idle 
[    0.079030] 9635_l12: 2700 mV normal idle 
[    0.079606] 9635_l13: 1800 <--> 2850 mV at 1800 mV normal idle 
[    0.080270] 9635_l14: 1800 <--> 2850 mV at 1800 mV normal idle 
[    0.080867] 9635_l15: 1800 mV normal idle 
[    0.081455] 9635_l16: 950 mV normal idle 
[    0.081954] i2c-msm-v2 78b7000.i2c: probing driver i2c-msm-v2
[    0.082026] i2c-msm-v2 78b7000.i2c: error on clk_get(core_clk):-517
[    0.082039] i2c-msm-v2 78b7000.i2c: error probe() failed with err:-517
[    0.082068] platform 78b7000.i2c: Driver i2c-msm-v2 requests probe deferral
[    0.082183] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,core-limit-temp. err=-22. KTM continues
[    0.082199] msm-thermal qcom,msm-thermal.24: probe_freq_mitigation:Failed reading node=/soc/qcom,msm-thermal, key=qcom,freq-mitigation-temp. err=-22. KTM continues
[    0.082214] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,rpm-phase-resource-type err=-22. KTM continues
[    0.082229] msm-thermal qcom,msm-thermal.24: msm_thermal:Failed reading node=/soc/qcom,msm-thermal, key=qcom,gfx-sensor-id. err=-22. KTM continues
[    0.082243] msm-thermal qcom,msm-thermal.24: probe_therm_reset:Failed reading node=/soc/qcom,msm-thermal, key=qcom,therm-reset-temp err=-22. KTM continues
[    0.082424] msm-thermal qcom,msm-thermal.24: probe_psm:Failed reading node=/soc/qcom,msm-thermal, key=qcom,pmic-sw-mode-temp. err=-22. KTM continues
[    0.082788] msm-thermal qcom,msm-thermal.24: probe_ocr:Failed reading node=/soc/qcom,msm-thermal, key=qcom,pmic-opt-curr-temp err:-22. KTM continues
[    0.082799] msm_thermal:get_kernel_cluster_info CPU0 topology not initialized.
[    0.084041] msm-clock-controller b008018.qcom,a7pll: registered clocks
[    0.097385] msm-clock-controller 1800000.qcom,gcc: registered clocks
[    0.097685] clock-a7 b010008.qcom,clock-a7: No speed/PVS binning available. Defaulting to 0!
[    0.098685] i2c-msm-v2 78b7000.i2c: probing driver i2c-msm-v2
[    0.098757] AXI: msm_bus_scale_register_client(): msm_bus_scale_register_client: Bus driver not ready.
[    0.098770] i2c-msm-v2 78b7000.i2c: msm_bus_scale_register_client(mstr-id:86):0 (not a problem)
[    0.099189] irq: no irq domain found for /soc/wcd9xxx-irq !
[    0.099576] kworker/u2:2 (26) used greatest stack depth: 6908 bytes left
[    0.099662] kworker/u2:2 (25) used greatest stack depth: 6748 bytes left
[    0.125532] bio: create slab <bio-0> at 0
[    0.126504] KPI: Bootloader start count = 61166
[    0.126516] KPI: Bootloader end count = 92868
[    0.126524] KPI: Bootloader display count = 4142007185
[    0.126530] KPI: Bootloader load kernel count = 21942
[    0.126537] KPI: Kernel MPM timestamp = 108359
[    0.126544] KPI: Kernel MPM Clock frequency = 32768
[    0.126568] socinfo_print: v0.10, id=234, ver=2.0, raw_id=2385, raw_ver=1, hw_plat=0, hw_plat_ver=0
[    0.126568]  accessory_chip=0, hw_plat_subtype=0, pmic_model=65544, pmic_die_revision=65537 foundry_id=1 serial_number=2558970810
[    0.126939] of_get_named_gpio_flags: can't parse gpios property
[    0.127093] ethernet_phy: no parameters
[    0.127261] of_get_named_gpio_flags: can't parse gpios property
[    0.127373] codec_2.15v: no parameters
[    0.127543] of_get_named_gpio_flags: can't parse gpios property
[    0.127652] wlan_vreg: no parameters
[    0.128015] vgaarb: loaded
[    0.128356] SCSI subsystem initialized
[    0.128627] usbcore: registered new interface driver usbfs
[    0.128692] usbcore: registered new interface driver hub
[    0.128876] usbcore: registered new device driver usb
[    0.130261] cma: Assigned CMA region at 0 to 1c.qcom,ion-heap device
[    0.130555] ION heap system created
[    0.130705] ION heap audio created at 0x8fc00000 with size af000
[    0.130973] msm_bus_fabric_init_driver
[    0.131204] msm_bus_device 580000.ad-hoc-bus: Dev 0
[    0.131227] msm_bus_device 580000.ad-hoc-bus: Util-fact is missing, default to 100
[    0.131237] msm_bus_device 580000.ad-hoc-bus: Vrail-comp is missing, default to 100
[    0.131388] msm_bus_device 580000.ad-hoc-bus: msmbus_coresight initialized
[    0.131422] msm_bus_device 580000.ad-hoc-bus: Dev 4096
[    0.131439] msm_bus_device 580000.ad-hoc-bus: Util-fact is missing, default to 100
[    0.131450] msm_bus_device 580000.ad-hoc-bus: Vrail-comp is missing, default to 100
[    0.131477] msm_bus_device 580000.ad-hoc-bus: Coresight support absent for bus: 4096
[    0.131509] msm_bus_device 580000.ad-hoc-bus: Dev 1024
[    0.131527] msm_bus_device 580000.ad-hoc-bus: Util-fact is missing, default to 100
[    0.131538] msm_bus_device 580000.ad-hoc-bus: Vrail-comp is missing, default to 100
[    0.131647] msm_bus_device 580000.ad-hoc-bus: msmbus_coresight initialized
[    0.133136] msm_bus_init_clk: Valid node clk node 0 ctx 0
[    0.133145] msm_bus_init_clk: Valid node clk node 0 ctx 1msm_bus_init_clk: Valid node clk node 4096 ctx 0
[    0.133265] msm_bus_init_clk: Valid node clk node 4096 ctx 1msm_bus_init_clk: Valid node clk node 1024 ctx 0
[    0.133352] msm_bus_init_clk: Valid node clk node 1024 ctx 1<3>[    0.139819] ipa ipa_uc_state_check:265 uC interface not initialized
[    0.142466] sps:BAM 0x07904000 is registered.
[    0.143586] ipa ipa_uc_state_check:265 uC interface not initialized
[    0.143851] sps:BAM 0x07904000 (va:0xd0ac0000) enabled: ver:0x26, number of pipes:20
[    0.146133] ipa ipa_uc_state_check:265 uC interface not initialized
[    0.147219] ipa ipa_uc_state_check:265 uC interface not initialized
[    0.150110] IPA driver initialization was successful.
[    0.150644] gdsc_pcie: no parameters
[    0.150931] gdsc_usb30: no parameters
[    0.151630] Advanced Linux Sound Architecture Driver Initialized.
[    0.152262] Bluetooth: Core ver 2.16
[    0.152323] NET: Registered protocol family 31
[    0.152331] Bluetooth: HCI device and connection manager initialized
[    0.152350] Bluetooth: HCI socket layer initialized
[    0.152364] Bluetooth: L2CAP socket layer initialized
[    0.152407] Bluetooth: SCO socket layer initialized
[    0.152764] cfg80211: Calling CRDA to update world regulatory domain
[    0.152799] cfg80211: World regulatory domain updated:
[    0.152807] cfg80211:   (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp)
[    0.152816] cfg80211:   (2402000 KHz - 2472000 KHz @ 40000 KHz), (300 mBi, 2000 mBm)
[    0.152824] cfg80211:   (2457000 KHz - 2482000 KHz @ 40000 KHz), (300 mBi, 2000 mBm)
[    0.152833] cfg80211:   (2474000 KHz - 2494000 KHz @ 20000 KHz), (300 mBi, 2000 mBm)
[    0.152841] cfg80211:   (5170000 KHz - 5250000 KHz @ 80000 KHz), (300 mBi, 2000 mBm)
[    0.152849] cfg80211:   (5250000 KHz - 5330000 KHz @ 80000 KHz), (300 mBi, 2000 mBm)
[    0.152857] cfg80211:   (5490000 KHz - 5710000 KHz @ 80000 KHz), (300 mBi, 2000 mBm)
[    0.152866] cfg80211:   (5735000 KHz - 5835000 KHz @ 80000 KHz), (300 mBi, 2000 mBm)
[    0.152874] cfg80211:   (57240000 KHz - 63720000 KHz @ 2160000 KHz), (N/A, 0 mBm)
[    0.153163] pcie:pcie_init.
[    0.157767] msm_pcie_probe: PCIe: RC0 could not get pinctrl sleep state
[    0.158774] Switching to clocksource arch_sys_counter
[    0.191211] NET: Registered protocol family 2
[    0.191753] TCP established hash table entries: 2048 (order: 2, 16384 bytes)
[    0.191897] TCP bind hash table entries: 2048 (order: 3, 40960 bytes)
[    0.191946] TCP: Hash tables configured (established 2048 bind 2048)
[    0.192041] TCP: reno registered
[    0.192081] UDP hash table entries: 256 (order: 1, 12288 bytes)
[    0.192130] UDP-Lite hash table entries: 256 (order: 1, 12288 bytes)
[    0.192417] NET: Registered protocol family 1
[    0.192462] PCI: CLS 0 bytes, default 64
[    0.206182] yaffs: yaffs built Oct 22 2018 15:15:39 Installing.
[    0.206217] msgmni has been set to 267
[    0.207374] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 248)
[    0.207387] io scheduler noop registered
[    0.207394] io scheduler deadline registered
[    0.207414] io scheduler row registered
[    0.207597] io scheduler cfq registered (default)
[    0.207786] gpiochip_find_base: found new base at 920
[    0.207897] gpiochip_add: registered GPIOs 920 to 923 on device: pmd9635-gpio
[    0.208095] qcom,qpnp-pin qpnp-pin-ce4d8000: qpnp_pin_probe: gpio_chip registered between 920-923
[    0.208484] gpiochip_find_base: found new base at 916
[    0.208595] gpiochip_add: registered GPIOs 916 to 919 on device: pmd9635-mpp
[    0.209013] qcom,qpnp-pin qpnp-pin-ce4d8200: qpnp_pin_probe: gpio_chip registered between 916-919
[    0.209392] gpiochip_find_base: found new base at 884
[    0.209490] gpiochip_add: registered GPIOs 884 to 915 on device: smp2p
[    0.209957] gpiochip_find_base: found new base at 852
[    0.210076] gpiochip_add: registered GPIOs 852 to 883 on device: smp2p
[    0.210119] gpiochip_find_base: found new base at 820
[    0.210210] gpiochip_add: registered GPIOs 820 to 851 on device: smp2p
[    0.210683] gpiochip_find_base: found new base at 788
[    0.210785] gpiochip_add: registered GPIOs 788 to 819 on device: smp2p
[    0.210827] gpiochip_find_base: found new base at 756
[    0.210915] gpiochip_add: registered GPIOs 756 to 787 on device: slave-kernel
[    0.211024] platform qcom,smp2pgpio-ssr-smp2p-1-in.8: Driver smp2pgpio requests probe deferral
[    0.211063] gpiochip_find_base: found new base at 756
[    0.211156] gpiochip_add: registered GPIOs 756 to 787 on device: master-kernel
[    0.211247] platform qcom,smp2pgpio-ssr-smp2p-1-out.9: Driver smp2pgpio requests probe deferral
[    0.214764] msm_rpm_log_probe: OK
[    0.217670] of_get_named_gpio_flags exited with status -517
[    0.217687] pil-q6v5-mss 4080000.qcom,mss: [modem]: Error getting proxy unvoting gpio
[    0.217823] platform 4080000.qcom,mss: Driver pil-q6v5-mss requests probe deferral
[    0.219732] msm_serial_hsl_probe: detected port #0 (ttyHSL0)
[    0.219768] AXI: get_pdata(): Error: Client name not found
[    0.219778] AXI: msm_bus_cl_get_pdata(): client has to provide missing entry for successful registration
[    0.219784] msm_serial_hsl_probe: Bus scaling is disabled
[    0.219869] 78b1000.serial: ttyHSL0 at MMIO 0x78b1000 (irq = 141) is a MSM
[    0.219923] msm_hsl_console_setup: console setup on port #0
[    1.681249] console [ttyHSL0] enabled
[    1.685256] msm_serial_hsl_init: driver initialized
[    1.701526] brd: module loaded
[    1.706472] loop: module loaded
[    1.710539] SCSI Media Changer driver v0.25 
[    1.720261] sps: BAM device 0x07984000 is not registered yet.
[    1.725554] sps:BAM 0x07984000 is registered.
[    1.729217] msm_nand_bam_init: msm_nand_bam_init: BAM device registered: bam_handle 0xcdda8200
[    1.738869] sps:BAM 0x07984000 (va:0xd0ba0000) enabled: ver:0x18, number of pipes:7
[    1.749945] msm_nand_parse_smem_ptable: Parsing partition table info from SMEM
[    1.756170] msm_nand_parse_smem_ptable: SMEM partition table found: ver: 4 len: 18
[    1.763758] msm_nand_version_check: nand_major:1, nand_minor:3, qpic_major:1, qpic_minor:1
[    1.771983] msm_nand_scan: NAND Id: 0x2690ac2c Buswidth: 8Bits Density: 512 MByte
[    1.779414] msm_nand_scan: pagesize: 4096 Erasesize: 262144 oobsize: 224 (in Bytes)
[    1.787030] msm_nand_scan: BCH ECC: 8 Bit
[    1.791048] msm_nand_scan: CFG0: 0x290409c0,           CFG1: 0x08045d5c
[    1.791048]             RAWCFG0: 0x2b8401c0,        RAWCFG1: 0x0005055d
[    1.791048]           ECCBUFCFG: 0x00000203,      ECCBCHCFG: 0x42040d10
[    1.791048]           RAWECCCFG: 0x42000d11, BAD BLOCK BYTE: 0x00000175
[    1.817439] Creating 18 MTD partitions on "7980000.nand":
[    1.822817] 0x000000000000-0x000000280000 : "sbl"
[    1.828264] 0x000000280000-0x000000500000 : "mibib"
[    1.833065] 0x000000500000-0x000001100000 : "efs2"
[    1.837858] 0x000001100000-0x000001200000 : "tz"
[    1.842547] 0x000001200000-0x000001280000 : "rpm"
[    1.847056] 0x000001280000-0x000001300000 : "aboot"
[    1.851941] 0x000001300000-0x000001b00000 : "boot"
[    1.856675] 0x000001b00000-0x000002b80000 : "scrub"
[    1.861619] 0x000002b80000-0x000006340000 : "modem"
[    1.866422] 0x000006340000-0x000006540000 : "rfbackup"
[    1.871606] 0x000006540000-0x000006740000 : "oem"
[    1.876264] 0x000006740000-0x000006e40000 : "recovery"
[    1.881432] 0x000006e40000-0x00000aa40000 : "cache"
[    1.886240] 0x00000aa40000-0x00000b3c0000 : "recoveryfs"
[    1.891523] 0x00000b3c0000-0x00000c2c0000 : "cdrom"
[    1.896343] 0x00000c2c0000-0x00000e0c0000 : "jrdresource"
[    1.901827] 0x00000e0c0000-0x000011dc0000 : "extern"
[    1.906688] 0x000011dc0000-0x000020000000 : "system"
[    1.911705] msm_nand_probe: NANDc phys addr 0x7980000, BAM phys addr 0x7984000, BAM IRQ 279
[    1.919351] msm_nand_probe: Allocated DMA buffer at virt_addr 0xcec48000, phys_addr 0x8ec48000
[    1.929473] of_get_named_gpio_flags: can't parse gpios property
[    1.929575] of_get_named_gpio_flags: can't parse gpios property
[    1.929585] of_get_named_gpio_flags: can't parse gpios property
[    1.929593] of_get_named_gpio_flags: can't parse gpios property
[    1.929601] of_get_named_gpio_flags: can't parse gpios property
[    1.929609] of_get_named_gpio_flags: can't parse gpios property
[    1.929616] of_get_named_gpio_flags: can't parse gpios property
[    1.931043] PPP generic driver version 2.4.2
[    1.945766] msm_pcie_enable: PCIe: Assert the reset of endpoint of RC0.
[    1.957056] pcie_pipe_clk
[    1.958636] pcie_pipe_clk_src
[    1.961587]             CMD_RCGR: 0x80000000
[    1.965840]             CFG_RCGR: 0x00000200
[    1.970093] gcc_pcie_pipe_clk
[    1.973046]                 CBCR: 0x80004ff1
[    1.977297] ------------[ cut here ]------------
[    1.981910] WARNING: at /home/kang.chen/hh70/ee/MDM9640/mdm9640-le-3-0_amss_standard_oem.git/apps_proc/kernel/drivers/clk/qcom/clock-local2.c:413 branch_clk_halt_check+0xfc/0x124()
[    1.997957] gcc_pcie_pipe_clk: status stuck off
[    2.002298] Modules linked in:
[    2.005512] CPU: 0 PID: 1 Comm: swapper Not tainted 3.10.49 #1
[    2.011342] [<c0014fc0>] (unwind_backtrace+0x0/0x11c) from [<c00122dc>] (show_stack+0x10/0x14)
[    2.019930] [<c00122dc>] (show_stack+0x10/0x14) from [<c0022b78>] (warn_slowpath_common+0x4c/0x68)
[    2.028871] [<c0022b78>] (warn_slowpath_common+0x4c/0x68) from [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c)
[    2.038417] [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c) from [<c051501c>] (branch_clk_halt_check+0xfc/0x124)
[    2.048141] [<c051501c>] (branch_clk_halt_check+0xfc/0x124) from [<c0515d50>] (branch_clk_enable+0xe4/0xf0)
[    2.057862] [<c0515d50>] (branch_clk_enable+0xe4/0xf0) from [<c05125f0>] (clk_enable+0x148/0x188)
[    2.066717] [<c05125f0>] (clk_enable+0x148/0x188) from [<c0255ddc>] (msm_pcie_enable+0x15dc/0x2344)
[    2.075747] [<c0255ddc>] (msm_pcie_enable+0x15dc/0x2344) from [<c0256c6c>] (msm_pcie_enumerate+0x128/0x644)
[    2.085468] [<c0256c6c>] (msm_pcie_enumerate+0x128/0x644) from [<c036ac18>] (cnss_probe+0x4a0/0xc20)
[    2.094584] [<c036ac18>] (cnss_probe+0x4a0/0xc20) from [<c02ee434>] (platform_drv_probe+0x14/0x18)
[    2.103522] [<c02ee434>] (platform_drv_probe+0x14/0x18) from [<c02ed18c>] (driver_probe_device+0x12c/0x330)
[    2.113242] [<c02ed18c>] (driver_probe_device+0x12c/0x330) from [<c02ed43c>] (__driver_attach+0x68/0x8c)
[    2.122706] [<c02ed43c>] (__driver_attach+0x68/0x8c) from [<c02eb694>] (bus_for_each_dev+0x70/0x84)
[    2.131733] [<c02eb694>] (bus_for_each_dev+0x70/0x84) from [<c02ec770>] (bus_add_driver+0x100/0x244)
[    2.140847] [<c02ec770>] (bus_add_driver+0x100/0x244) from [<c02ed98c>] (driver_register+0x9c/0x124)
[    2.149963] [<c02ed98c>] (driver_register+0x9c/0x124) from [<c0008818>] (do_one_initcall+0xb8/0x160)
[    2.159093] ---[ end trace cbc00e844c4e59b1 ]---
[    2.174130] msm_pcie_enable: PCIe PHY RC0 failed to come up!
[    2.182840] msm_pcie_enumerate: PCIe: failed to enable RC0.
[    2.187368] cnss_probe: Failed to enable PCIe RC0!
[    2.194803] usbcore: registered new interface driver asix
[    2.199293] usbcore: registered new interface driver ax88179_178a
[    2.205284] usbcore: registered new interface driver cdc_ether
[    2.211189] usbcore: registered new interface driver smsc75xx
[    2.216848] usbcore: registered new interface driver smsc95xx
[    2.222611] usbcore: registered new interface driver net1080
[    2.228197] usbcore: registered new interface driver cdc_subset
[    2.234164] usbcore: registered new interface driver zaurus
[    2.239893] usbcore: registered new interface driver cdc_ncm
[    2.245717] NET: Registered protocol family 27
[    2.253880] msm_sharedmem: sharedmem_register_qmi: qmi init successful
[    2.260049] of_get_named_gpio_flags: can't parse gpios property
[    2.260067] msm-dwc3 8a00000.ssusb: unable to read platform data tx fifo size
[    2.269184] usbcore: registered new interface driver usb-storage
[    2.274192] usbcore: registered new interface driver ums-alauda
[    2.280130] usbcore: registered new interface driver ums-cypress
[    2.286080] usbcore: registered new interface driver ums-datafab
[    2.292095] usbcore: registered new interface driver ums-freecom
[    2.298059] usbcore: registered new interface driver ums-isd200
[    2.303982] usbcore: registered new interface driver ums-jumpshot
[    2.310059] usbcore: registered new interface driver ums-karma
[    2.315852] usbcore: registered new interface driver ums-onetouch
[    2.321951] usbcore: registered new interface driver ums-sddr09
[    2.327844] usbcore: registered new interface driver ums-sddr55
[    2.333758] usbcore: registered new interface driver ums-usbat
[    2.340907] qcom,qpnp-rtc qpnp-rtc-ce4d8400: rtc core: registered qpnp_rtc as rtc0
[    2.347661] i2c /dev entries driver
[    2.351679] unable to find DT imem DLOAD mode node
[    2.355950] unable to find DT imem EDLOAD mode node
[    2.389082] Bluetooth: HCI UART driver ver 2.2
[    2.392489] Bluetooth: HCI H4 protocol initialized
[    2.397262] Bluetooth: HCI_IBS protocol initialized
[    2.402374] bt_dt_parse_vreg_info: qca,bt-vdd-io: is not provided in device tree
[    2.409755] bt_dt_parse_vreg_info: qca,bt-vdd-xtal: is not provided in device tree
[    2.417106] bt_power bt_qca6174.17: no qca,bt-vdd-pa-voltage-level property
[    2.424036] bt_dt_parse_vreg_info: qca,bt-vdd-ldo: is not provided in device tree
[    2.431482] bt_dt_parse_vreg_info: qca,bt-chip-pwd: is not provided in device tree
[    2.439623] cpuidle: using governor ladder
[    2.443097] cpuidle: using governor menu
[    2.447037] sdhci: Secure Digital Host Controller Interface driver
[    2.453197] sdhci: Copyright(c) Pierre Ossman
[    2.457502] sdhci-pltfm: SDHCI platform and OF driver helper
[    2.463721] of_get_named_gpio_flags: can't parse gpios property
[    2.466322] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    2.472461] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    2.518875] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    2.526975] usbcore: registered new interface driver usbhid
[    2.531555] usbhid: USB HID core driver
[    2.536461] sps:BAM 0x08b04000 is registered.
[    2.539996] qcom,qpnp-power-on qpnp-power-on-ce4d3e00: PMIC@SID0 Power-on reason: Triggered from Hard Reset and 'cold' boot
[    2.550939] qcom,qpnp-power-on qpnp-power-on-ce4d3e00: PMIC@SID0: Power-off reason: Triggered from PS_HOLD (PS_HOLD/MSM controlled shutdown)
[    2.563735] input: qpnp_pon as /devices/virtual/input/input0
[    2.569779] PMIC@SID0: PMD9635 v1.1 options: 3, 0, 2, 2
[    2.576138] devfreq qcom,cpubw.20: Couldn't update frequency transition information.
[    2.583555] coresight-fuse a601c.fuse: Fuse initialized
[    2.588613] coresight-cti 810000.cti: CTI initialized
[    2.593324] coresight-cti 811000.cti: CTI initialized
[    2.598311] coresight-cti 812000.cti: CTI initialized
[    2.604387] coresight-cti 813000.cti: CTI initialized
[    2.608692] coresight-cti 814000.cti: CTI initialized
[    2.614260] coresight-cti 815000.cti: CTI initialized
[    2.618710] coresight-cti 816000.cti: CTI initialized
[    2.623752] coresight-cti 817000.cti: CTI initialized
[    2.628768] coresight-cti 818000.cti: CTI initialized
[    2.634236] coresight-cti 843000.cti: CTI initialized
[    2.639104] coresight-cti 838000.cti: CTI initialized
[    2.643997] msm-dwc3 8a00000.ssusb: DWC3 in low power mode
[    2.649256] coresight-cti 83c000.cti: CTI initialized
[    2.654604] coresight-csr 801000.csr: CSR initialized
[    2.659952] coresight-tmc 826000.tmc: Byte Counter feature enabled
[    2.665941] sps:BAM 0x00884000 is registered.
[    2.669829] coresight-tmc 826000.tmc: TMC initialized
[    2.675059] coresight-tmc 825000.tmc: TMC initialized
[    2.680327] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    2.687515] coresight-funnel 821000.funnel: FUNNEL initialized
[    2.693318] coresight-replicator 824000.replicator: REPLICATOR initialized
[    2.700273] coresight-stm 802000.stm: STM initialized
[    2.705165] coresight-hwevent 86c000.hwevent: Hardware Event driver initialized
[    2.712683] coresight-etm 842000.etm: ETM initialized
[    2.717768] coresight-modem-etm modem_etm0.13: Modem ETM initialized
[    2.724132] coresight-rpm-etm rpm_etm0.12: RPM ETM initialized
[    2.729702] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    2.742768] msm-compr-dsp qcom,msm-compr-dsp.34: msm_compr_probe: dev name qcom,msm-compr-dsp.34
[    2.751392] platform qcom,msm-voip-dsp.35: Driver msm-voip-dsp requests probe deferral
[    2.758690] platform qcom,msm-pcm-voice.36: Driver msm-pcm-voice requests probe deferral
[    2.767304] msm_pcm_probe: dev name qcom,msm-voice-host-pcm.41
[    2.776454] mdm9640-asoc-tomtom sound.28: Defering mdm9640_asoc_machine_probe, q6_modem_state 0
[    2.784183] platform sound.28: Driver mdm9640-asoc-tomtom requests probe deferral
[    2.791843] Netfilter messages via NETLINK v0.30.
[    2.796341] nf_conntrack version 0.5.0 (2138 buckets, 8552 max)
[    2.802647] ctnetlink v0.93: registering with nfnetlink.
[    2.807892] ip_set: protocol 6
[    2.810873] ip_tables: (C) 2000-2006 Netfilter Core Team
[    2.815979] TCP: cubic registered
[    2.819915] NET: Registered protocol family 10
[    2.824272] ip6_tables: (C) 2000-2006 Netfilter Core Team
[    2.829148] sit: IPv6 over IPv4 tunneling driver
[    2.834107] NET: Registered protocol family 17
[    2.838032] Bridge firewalling registered
[    2.841975] Ebtables v2.0 registered
[    2.845849] Bluetooth: RFCOMM TTY layer initialized
[    2.850416] Bluetooth: RFCOMM socket layer initialized
[    2.855467] Bluetooth: RFCOMM ver 1.11
[    2.859225] Bluetooth: BNEP (Ethernet Emulation) ver 1.3
[    2.864493] Bluetooth: BNEP filters: protocol multicast
[    2.869733] Bluetooth: BNEP socket layer initialized
[    2.874652] Bluetooth: HIDP (Human Interface Emulation) ver 1.2
[    2.880585] Bluetooth: HIDP socket layer initialized
[    2.885688] gpiochip_find_base: found new base at 756
[    2.885814] gpiochip_add: registered GPIOs 756 to 787 on device: slave-kernel
[    2.886441] gpiochip_find_base: found new base at 724
[    2.886564] gpiochip_add: registered GPIOs 724 to 755 on device: master-kernel
[    2.888939] of_get_named_gpio_flags: can't parse gpios property
[    2.891538] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    2.897641] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    2.938875] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    2.945286] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    2.952513] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    2.960619] mdm9640-asoc-tomtom sound.28: Defering mdm9640_asoc_machine_probe, q6_modem_state 0
[    2.968290] platform sound.28: Driver mdm9640-asoc-tomtom requests probe deferral
[    2.976255] of_get_named_gpio_flags: can't parse gpios property
[    2.978721] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    2.984856] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    3.028876] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    3.035275] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    3.042512] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    3.050073] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 5
[    3.145380] codec_2.15v: disabling
[    3.147778] regulator-dummy: disabling
[    3.152186] mdm9640-asoc-tomtom sound.28: Defering mdm9640_asoc_machine_probe, q6_modem_state 0
[    3.160313] platform sound.28: Driver mdm9640-asoc-tomtom requests probe deferral
[    3.168118] of_get_named_gpio_flags: can't parse gpios property
[    3.170615] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    3.176716] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    3.218895] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    3.225305] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    3.232535] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    3.239879] UBI-0: ubi_attach_mtd_dev:attaching mtd17 to ubi0
[    4.076936] UBI-0: scan_all:scanning is finished
[    4.087485] UBI-0: ubi_attach_mtd_dev:attached mtd17 (name "system", size 226 MiB)
[    4.094056] UBI-0: ubi_attach_mtd_dev:PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    4.102630] UBI-0: ubi_attach_mtd_dev:min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    4.111133] UBI-0: ubi_attach_mtd_dev:VID header offset: 4096 (aligned 4096), data offset: 8192
[    4.119812] UBI-0: ubi_attach_mtd_dev:good PEBs: 905, bad PEBs: 0, corrupted PEBs: 0
[    4.127521] UBI-0: ubi_attach_mtd_dev:user volume: 2, internal volumes: 1, max. volumes count: 128
[    4.136482] UBI-0: ubi_attach_mtd_dev:max/mean erase counter: 36/18, WL threshold: 4096, image sequence number: 35657280
[    4.147333] UBI-0: ubi_attach_mtd_dev:available PEBs: 0, total reserved PEBs: 905, PEBs reserved for bad PEB handling: 40
[    4.158279] UBI-0: ubi_thread:background thread "ubi_bgt0d" started, PID 97
[    4.165821] slic3218x_codec_devtree_pdata(): Debug, bus_num = 1, chip_select = 0, max_speed = 960000, spi_mode = 3, buf_size = 4096.
[    4.177199] slic3218x_codec_devtree_pdata(): Debug, reset = 1016, irq = 1017.
[    4.187650] slic3218x_codec_register_spidev(): Info, busnum=1 cs=0 bufsiz=4096 maxspeed=960000
[    4.195540] input: slic3218x_state as /devices/silicon_labs.50/input/input1
[    4.203122] mdm9640-asoc-tomtom sound.28: Defering mdm9640_asoc_machine_probe, q6_modem_state 0
[    4.211052] RNDIS_IPA module is loaded.
[    4.215096] file system registered
[    4.218125] mbim_init: initialize 1 instances
[    4.222464] platform sound.28: Driver mdm9640-asoc-tomtom requests probe deferral
[    4.230001] mbim_init: Initialized 1 ports
[    4.233937] mbim_bam_setup: no_ports:1
[    4.238240] of_get_named_gpio_flags: can't parse gpios property
[    4.239271] mbim_bam_setup: Initialized 1 ports
[    4.244087] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    4.251228] rndis_qc_init: initialize rndis QC instance
[    4.256031] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    4.261627] android_usb gadget: Mass Storage Function, version: 2009/09/11
[    4.268433] android_usb gadget: Number of LUNs=2
[    4.273203]  lun0: LUN: removable file: (no medium)
[    4.278012]  lun1: LUN: removable file: (no medium)
[    4.283768] android_usb gadget: android_usb ready
[    4.288563] qcom,qpnp-rtc qpnp-rtc-ce4d8400: setting system clock to 1970-01-03 23:59:41 UTC (259181)
[    4.298933] msm_thermal:interrupt_mode_init Interrupt mode init
[    4.304877] parse_cluster_params(): Ignoring cluster params
[    4.309506] /soc/qcom,lpm-levels/qcom,pm-cluster@0: No CPU phandle, assuming single cluster
[    4.318943] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    4.325399] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    4.332866] rmnet_ipa started initialization
[    4.336497] IPA SSR support = False
[    4.340016] IPA ipa-loaduC = False
[    4.345305] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    4.353833] rmnet_ipa completed initialization
[    4.357955] clock_late_init: Removing enables held for handed-off clocks
[    4.364704] mdm9640-asoc-tomtom sound.28: Defering mdm9640_asoc_machine_probe, q6_modem_state 0
[    4.372745] platform sound.28: Driver mdm9640-asoc-tomtom requests probe deferral
[    4.381235] of_get_named_gpio_flags: can't parse gpios property
[    4.381772] ALSA device list:
[    4.383699]   No soundcards found.
[    4.391315] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[    4.397417] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[    4.428931] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[    4.437624] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[    4.444759] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
[    4.458865] UBIFS-0: background thread "ubifs_bgt0_0" started, PID 109
[    4.512999] UBIFS-0: recovery needed
[    4.691387] UBIFS-0: recovery completed
[    4.694293] UBIFS-0: mounted UBI, volume 0, name "rootfs"
[    4.699638] UBIFS-0: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    4.708880] UBIFS-0: FS size: 58408960 bytes (55 MiB, 230 LEBs), journal size 9404416 bytes (8 MiB, 38 LEBs)
[    4.718663] UBIFS-0: reserved for root: 0 bytes (0 KiB)
[    4.723897] UBIFS-0: media format: w4/r0 (latest is w4/r0), UUID F18A169B-458F-4BDE-9A9F-D0B49B0EE9B2, small LPT model
[    4.736675] VFS: Mounted root (ubifs filesystem) on device 0:11.
[    4.742112] Freeing unused kernel memory: 332K (c0ac6000 - c0b19000)
[    5.078912] mount (112) used greatest stack depth: 5108 bytes left
[    5.100255] stty (113) used greatest stack depth: 4996 bytes left
[    5.182540] mkdir (123) used greatest stack depth: 4848 bytes left
[    5.408311] msm-dwc3 8a00000.ssusb: DWC3 exited from low power mode
[    5.418862] ------------[ cut here ]------------
[    5.422453] WARNING: at /home/kang.chen/hh70/ee/MDM9640/mdm9640-le-3-0_amss_standard_oem.git/apps_proc/kernel/kernel/irq/manage.c:457 enable_irq+0x60/0x74()
[    5.436417] Unbalanced enable for IRQ 163
[    5.440407] Modules linked in:
[    5.443452] CPU: 0 PID: 90 Comm: kworker/0:2 Tainted: G        W    3.10.49 #1
[    5.450657] Workqueue: events dwc3_otg_sm_work
[    5.455092] [<c0014fc0>] (unwind_backtrace+0x0/0x11c) from [<c00122dc>] (show_stack+0x10/0x14)
[    5.463682] [<c00122dc>] (show_stack+0x10/0x14) from [<c0022b78>] (warn_slowpath_common+0x4c/0x68)
[    5.472623] [<c0022b78>] (warn_slowpath_common+0x4c/0x68) from [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c)
[    5.482170] [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c) from [<c00567ec>] (enable_irq+0x60/0x74)
[    5.490852] [<c00567ec>] (enable_irq+0x60/0x74) from [<c03ac524>] (dwc3_msm_resume+0x510/0x570)
[    5.499534] [<c03ac524>] (dwc3_msm_resume+0x510/0x570) from [<c02f1788>] (pm_generic_runtime_resume+0x2c/0x38)
[    5.509515] [<c02f1788>] (pm_generic_runtime_resume+0x2c/0x38) from [<c02f57a4>] (__rpm_callback+0x34/0x5c)
[    5.519238] [<c02f57a4>] (__rpm_callback+0x34/0x5c) from [<c02f5828>] (rpm_callback+0x5c/0x74)
[    5.527831] [<c02f5828>] (rpm_callback+0x5c/0x74) from [<c02f68a8>] (rpm_resume+0x444/0x588)
[    5.536251] [<c02f68a8>] (rpm_resume+0x444/0x588) from [<c02f6a58>] (__pm_runtime_resume+0x6c/0x88)
[    5.545280] [<c02f6a58>] (__pm_runtime_resume+0x6c/0x88) from [<c03ad1fc>] (dwc3_otg_sm_work+0x3f4/0x80c)
[    5.554827] [<c03ad1fc>] (dwc3_otg_sm_work+0x3f4/0x80c) from [<c003b91c>] (process_one_work+0x278/0x414)
[    5.564288] [<c003b91c>] (process_one_work+0x278/0x414) from [<c003c4d0>] (worker_thread+0x224/0x358)
[    5.573491] [<c003c4d0>] (worker_thread+0x224/0x358) from [<c0040f6c>] (kthread+0xa0/0xac)
[    5.581739] [<c0040f6c>] (kthread+0xa0/0xac) from [<c000e5d8>] (ret_from_fork+0x14/0x3c)
[    5.589803] ---[ end trace cbc00e844c4e59b3 ]---
[    5.721023] mdev (125) used greatest stack depth: 4360 bytes left
[    5.926182] enable_store: android_usb: already disabled
[    5.953853] UBIFS-0: background thread "ubifs_bgt0_1" started, PID 185
[    6.073741] UBIFS-0: recovery needed
[    6.098908] read descriptors
[    6.100761] read strings
[    6.103300] rndis_qc_function_bind_config: rndis_qc_function_bind_config MAC: 00:00:00:00:00:00
[    6.258844] UBIFS-0: recovery completed
[    6.261758] UBIFS-0: mounted UBI, volume 1, name "usrfs"
[    6.267000] UBIFS-0: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    6.276256] UBIFS-0: FS size: 155164672 bytes (147 MiB, 611 LEBs), journal size 9404416 bytes (8 MiB, 38 LEBs)
[    6.286230] UBIFS-0: reserved for root: 0 bytes (0 KiB)
[    6.291438] UBIFS-0: media format: w4/r0 (latest is w4/r0), UUID C7A1A86A-0553-4327-AA15-24F13F19A606, small LPT model
[    6.343309] UBI-1: ubi_attach_mtd_dev:attaching mtd8 to ubi1
[    6.546530] UBI-1: scan_all:scanning is finished
[    6.562027] UBI-1: ubi_attach_mtd_dev:attached mtd8 (name "modem", size 55 MiB)
[    6.568300] UBI-1: ubi_attach_mtd_dev:PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    6.582167] UBI-1: ubi_attach_mtd_dev:min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    6.589810] UBI-1: ubi_attach_mtd_dev:VID header offset: 4096 (aligned 4096), data offset: 8192
[    6.598335] UBI-1: ubi_attach_mtd_dev:good PEBs: 223, bad PEBs: 0, corrupted PEBs: 0
[    6.606143] UBI-1: ubi_attach_mtd_dev:user volume: 1, internal volumes: 1, max. volumes count: 128
[    6.615046] UBI-1: ubi_attach_mtd_dev:max/mean erase counter: 1/0, WL threshold: 4096, image sequence number: 1328192
[    6.625636] UBI-1: ubi_attach_mtd_dev:available PEBs: 0, total reserved PEBs: 223, PEBs reserved for bad PEB handling: 4
[    6.636475] UBI-1: ubi_thread:background thread "ubi_bgt1d" started, PID 213
[    6.775178] UBIFS-1: mounted UBI, volume 0, name "modem", R/O mode
[    6.780357] UBIFS-1: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    6.789632] UBIFS-1: FS size: 52060160 bytes (49 MiB, 205 LEBs), journal size 5210112 bytes (4 MiB, 21 LEBs)
[    6.799438] UBIFS-1: reserved for root: 0 bytes (0 KiB)
[    6.804630] UBIFS-1: media format: w4/r0 (latest is w4/r0), UUID 0F86CB1B-829F-41AC-8D5B-CB55714EE10F, small LPT model
[    6.838469] UBI-2: ubi_attach_mtd_dev:attaching mtd15 to ubi2
[    6.953707] UBI-2: scan_all:scanning is finished
[    6.968881] UBI-2: ubi_attach_mtd_dev:attached mtd15 (name "jrdresource", size 30 MiB)
[    6.975763] UBI-2: ubi_attach_mtd_dev:PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    6.989442] UBI-2: ubi_attach_mtd_dev:min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    6.996928] UBI-2: ubi_attach_mtd_dev:VID header offset: 4096 (aligned 4096), data offset: 8192
[    7.005761] UBI-2: ubi_attach_mtd_dev:good PEBs: 120, bad PEBs: 0, corrupted PEBs: 0
[    7.013400] UBI-2: ubi_attach_mtd_dev:user volume: 1, internal volumes: 1, max. volumes count: 128
[    7.022317] UBI-2: ubi_attach_mtd_dev:max/mean erase counter: 382/246, WL threshold: 4096, image sequence number: 34870392
[    7.033324] UBI-2: ubi_attach_mtd_dev:available PEBs: 0, total reserved PEBs: 120, PEBs reserved for bad PEB handling: 40
[    7.044267] UBI-2: ubi_thread:background thread "ubi_bgt2d" started, PID 229
[    7.062234] UBIFS-2: background thread "ubifs_bgt2_0" started, PID 232
[    7.120967] UBIFS-2: recovery needed
[    7.272139] UBIFS-2: recovery completed
[    7.275041] UBIFS-2: mounted UBI, volume 0, name "jrdresource"
[    7.280785] UBIFS-2: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    7.290066] UBIFS-2: FS size: 16760832 bytes (15 MiB, 66 LEBs), journal size 9404416 bytes (8 MiB, 38 LEBs)
[    7.299784] UBIFS-2: reserved for root: 0 bytes (0 KiB)
[    7.304976] UBIFS-2: media format: w4/r0 (latest is w4/r0), UUID BCF45907-F4EB-432C-9084-F3A51DC7DB76, small LPT model
>[    7.353267] mtd12 head is UBI#
[    7.359056] UBI-3: ubi_attach_mtd_dev:attaching mtd12 to ubi3
[    7.586721] UBI-3: scan_all:scanning is finished
[    7.602074] UBI-3: ubi_attach_mtd_dev:attached mtd12 (name "cache", size 60 MiB)
[    7.608435] UBI-3: ubi_attach_mtd_dev:PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    7.622230] UBI-3: ubi_attach_mtd_dev:min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    7.629868] UBI-3: ubi_attach_mtd_dev:VID header offset: 4096 (aligned 4096), data offset: 8192
[    7.638399] UBI-3: ubi_attach_mtd_dev:good PEBs: 240, bad PEBs: 0, corrupted PEBs: 0
[    7.646207] UBI-3: ubi_attach_mtd_dev:user volume: 1, internal volumes: 1, max. volumes count: 128
[    7.655090] UBI-3: ubi_attach_mtd_dev:max/mean erase counter: 2/0, WL threshold: 4096, image sequence number: 151644441
[    7.665869] UBI-3: ubi_attach_mtd_dev:available PEBs: 0, total reserved PEBs: 240, PEBs reserved for bad PEB handling: 40
[    7.676812] UBI-3: ubi_thread:background thread "ubi_bgt3d" started, PID 249
[    7.691676] UBIFS-3: background thread "ubifs_bgt3_0" started, PID 253
[    7.761222] UBIFS-3: recovery needed
[    7.886377] UBIFS-3: recovery completed
[    7.889325] UBIFS-3: mounted UBI, volume 0, name "jrd_vol"
[    7.894649] UBIFS-3: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    7.903961] UBIFS-3: FS size: 47235072 bytes (45 MiB, 186 LEBs), journal size 2285568 bytes (2 MiB, 9 LEBs)
[    7.913677] UBIFS-3: reserved for root: 2231028 bytes (2178 KiB)
[    7.919667] UBIFS-3: media format: w4/r0 (latest is w4/r0), UUID E790FA74-7A55-4A3D-9DF8-FC9A9C1709D0, small LPT model
[    7.952245] UBI-5: ubi_attach_mtd_dev:attaching mtd14 to ubi5
[    8.011802] UBI-5: scan_all:scanning is finished
[    8.026837] UBI-5: ubi_attach_mtd_dev:attached mtd14 (name "cdrom", size 15 MiB)
[    8.038165] UBI-5: ubi_attach_mtd_dev:PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[    8.045823] UBI-5: ubi_attach_mtd_dev:min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[    8.054288] UBI-5: ubi_attach_mtd_dev:VID header offset: 4096 (aligned 4096), data offset: 8192
[    8.063023] UBI-5: ubi_attach_mtd_dev:good PEBs: 60, bad PEBs: 0, corrupted PEBs: 0
[    8.070613] UBI-5: ubi_attach_mtd_dev:user volume: 1, internal volumes: 1, max. volumes count: 128
[    8.079546] UBI-5: ubi_attach_mtd_dev:max/mean erase counter: 3/0, WL threshold: 4096, image sequence number: 303301672
[    8.090294] UBI-5: ubi_attach_mtd_dev:available PEBs: 0, total reserved PEBs: 60, PEBs reserved for bad PEB handling: 8
[    8.101063] UBI-5: ubi_thread:background thread "ubi_bgt5d" started, PID 267
[    8.114055] UBIFS-5: background thread "ubifs_bgt5_0" started, PID 270
[    8.183849] UBIFS-5: recovery needed
[    8.225166] UBIFS-5: recovery completed
[    8.228070] UBIFS-5: mounted UBI, volume 0, name "ipqresource"
[    8.233831] UBIFS-5: LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[    8.243093] UBIFS-5: FS size: 9650176 bytes (9 MiB, 38 LEBs), journal size 3112960 bytes (2 MiB, 13 LEBs)
[    8.252636] UBIFS-5: reserved for root: 0 bytes (0 KiB)
[    8.257830] UBIFS-5: media format: w4/r0 (latest is w4/r0), UUID 51AAA7A9-877A-4DAA-9B33-2ABFEBC52994, small LPT model
[    8.789762] subsys-restart: __subsystem_get(): Changing subsys fw_name to modem
[    8.800452] pil-q6v5-mss 4080000.qcom,mss: modem: loading from 0x81800000 to 0x87c00000
>[    8.949094] QCMAP:start
[    8.953800] pil-q6v5-mss 4080000.qcom,mss: MBA: loading from 0x8ee00000 to 0x8ef00000
[    9.048453] pil-q6v5-mss 4080000.qcom,mss: MBA boot done
>[    9.508995] QTI:start
>[    9.581091] USB QCMAP NL IOCTL Snd GETNEIGH Succ
[    9.656002] ------------[ cut here ]------------
[    9.679305] WARNING: at /home/kang.chen/hh70/ee/MDM9640/mdm9640-le-3-0_amss_standard_oem.git/apps_proc/kernel/net/netfilter/nf_queue.c:35 nf_register_queue_handler+0x28/0x38()
[    6.135898] RNDIS_IPA NetDev was initialized
[    9.709377] Modules linked in:
[    9.711567] CPU: 0 PID: 432 Comm: sh Tainted: G        W    3.10.49 #1
[    9.718094] [<c0014fc0>] (unwind_backtrace+0x0/0x11c) from [<c00122dc>] (show_stack+0x10/0x14)
[    9.767899] [<c00122dc>] (show_stack+0x10/0x14) from [<c0022b78>] (warn_slowpath_common+0x4c/0x68)
[    9.775996] [<c0022b78>] (warn_slowpath_common+0x4c/0x68) from [<c0022d4c>] (warn_slowpath_null+0x18/0x20)
[    9.823160] [<c0022d4c>] (warn_slowpath_null+0x18/0x20) from [<c05df584>] (nf_register_queue_handler+0x28/0x38)
[    9.872960] [<c05df584>] (nf_register_queue_handler+0x28/0x38) from [<c05fafe0>] (proc_sip_segment+0x58/0x9c)
[    9.900807] [<c05fafe0>] (proc_sip_segment+0x58/0x9c) from [<c0123820>] (proc_sys_call_handler+0x9c/0xb8)
[    9.938938] [<c0123820>] (proc_sys_call_handler+0x9c/0xb8) from [<c012384c>] (proc_sys_write+0x10/0x18)
[    9.947304] [<c012384c>] (proc_sys_write+0x10/0x18) from [<c00d6484>] (vfs_write+0xd0/0x180)
[   10.026811] [<c00d6484>] (vfs_write+0xd0/0x180) from [<c00d6940>] (SyS_write+0x38/0x68)
[   10.048970] [<c00d6940>] (SyS_write+0x38/0x68) from [<c000e540>] (ret_fast_syscall+0x0/0x30)
[   10.056371] ---[ end trace cbc00e844c4e59b4 ]---
[   10.490876] device rndis0 entered promiscuous mode
>[   10.610514] QCMAP:Start DHCP server
>[   10.860657] QCMAP:DHCP server started
>[   10.866381] QCMAP:DHCP server started
[   10.883062] RNDIS_IPA NetDev was opened
[   10.904773] IPv6: ADDRCONF(NETDEV_UP): rndis0: link is not ready
[   11.668182] android_work: android_work: did not send uevent (0 0   (null))
[   11.872632] android_work: android_work: did not send uevent (0 0   (null))
[   12.017515] android_work: android_work: sent uevent USB_STATE=CONNECTED
[   12.050805] android_usb gadget: super-speed config #1: 86000c8.android_usb
[   12.056773] diag: USB channel diag connected
[   12.061070] msm-dwc3 8a00000.ssusb: Avail curr from USB = 500
[   12.129063] android_work: android_work: sent uevent USB_STATE=CONFIGURED
[   13.414620] nf_conntrack: automatic helper assignment is deprecated and it will be removed soon. Use the iptables CT target to attach helpers instead.
[   16.570281] pil-q6v5-mss 4080000.qcom,mss: modem: Brought out of reset
[   16.656089] pil-q6v5-mss 4080000.qcom,mss: Subsystem error monitoring/handling services are up
[   16.663775] pil-q6v5-mss 4080000.qcom,mss: modem: Power/Clock ready interrupt received
[   16.672976] M-Notify: General: 7
[   16.687448] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: no dapm match for VOICEMMODE1_DL --> VoiceMMode1 --> SEC_MI2S_RX_Voice Mixer
[   16.698695] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: Failed to add route VOICEMMODE1_DL -> VoiceMMode1 -> SEC_MI2S_RX_Voice Mixer
[   16.710805] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: no dapm match for VOICEMMODE2_DL --> VoiceMMode2 --> SEC_MI2S_RX_Voice Mixer
[   16.722959] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: Failed to add route VOICEMMODE2_DL -> VoiceMMode2 -> SEC_MI2S_RX_Voice Mixer
[   16.738455] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: no dapm match for VOICE2_STUB_DL --> Voice2 Stub --> INTERNAL_BT_SCO_RX_Voice Mixer
[   16.750335] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: Failed to add route VOICE2_STUB_DL -> Voice2 Stub -> INTERNAL_BT_SCO_RX_Voice Mixer
[   16.797100] msm-pcm-routing qcom,msm-pcm-routing.32: ASoC: mux SLIM_0_RX AANC MUX has no paths
[   16.809117] msm-dai-stub-dev qcom,msm-dai-stub-dtmf-tx.110: ASoC: no sink widget found for STUB_DTMF_TX
[   16.817984] msm-dai-stub-dev qcom,msm-dai-stub-dtmf-tx.110: ASoC: Failed to add route DTMF TX -> direct -> STUB_DTMF_TX
[   16.847940] apr_tal:Modem Is Up
[   16.888971] msm-dai-stub-dev qcom,msm-dai-stub-host-rx-capture-tx.111: ASoC: no sink widget found for STUB_HOST_RX_CAPTURE_TX
[   16.900013] diag: In diag_dci_write_proc, invalid data 0xcdd11000, peripheral: 0, len: 527
[   16.935993] Sending QMI_IPA_INIT_MODEM_DRIVER_REQ_V01
[   16.949310] ipa-wan handle_indication_req:128 not send indication
[   16.960931] ipa ipa_uc_response_hdlr:415 IPA uC loaded
[   16.965103] ipa ipa_uc_wdi_event_log_info_handler:326 WDI stats ofst=0x451a8
[   16.980551] QMI_IPA_INIT_MODEM_DRIVER_REQ_V01 response received
[   17.006888] msm-dai-stub-dev qcom,msm-dai-stub-host-rx-capture-tx.111: ASoC: Failed to add route CS-VOICE HOST RX CAPTURE -> direct -> STUB_HOST_RX_CAPTURE_TX
[   17.021666] msm-dai-stub-dev qcom,msm-dai-stub-host-rx-playback-rx.112: ASoC: no source widget found for STUB_HOST_RX_PLAYBACK_RX
[   17.032830] msm-dai-stub-dev qcom,msm-dai-stub-host-rx-playback-rx.112: ASoC: Failed to add route STUB_HOST_RX_PLAYBACK_RX -> direct -> CS-VOICE HOST RX PLAYBACK
[   17.046921] msm-dai-stub-dev qcom,msm-dai-stub-host-tx-capture-tx.113: ASoC: no sink widget found for STUB_HOST_TX_CAPTURE_TX
[   17.058568] msm-dai-stub-dev qcom,msm-dai-stub-host-tx-capture-tx.113: ASoC: Failed to add route CS-VOICE HOST TX CAPTURE -> direct -> STUB_HOST_TX_CAPTURE_TX
[   17.089846] msm-dai-stub-dev qcom,msm-dai-stub-host-tx-playback-rx.114: ASoC: no source widget found for STUB_HOST_TX_PLAYBACK_RX
[   17.100541] msm-dai-stub-dev qcom,msm-dai-stub-host-tx-playback-rx.114: ASoC: Failed to add route STUB_HOST_TX_PLAYBACK_RX -> direct -> CS-VOICE HOST TX PLAYBACK
[   17.116688] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> MultiMedia1 mapping ok
[   17.124438] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> VoIP mapping ok
[   17.131757] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> CS-VOICE mapping ok
[   17.139618] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> PRI_MI2S_RX_HOSTLESS mapping ok
[   17.148189] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> VoLTE mapping ok
[   17.155603] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-q6-afe-proxy-rx.10 mapping ok
[   17.164803] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-q6-afe-proxy-tx.10 mapping ok
[   17.174753] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> DTMF_RX_HOSTLESS mapping ok
[   17.189944] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-dtmf-tx.110 mapping ok
[   17.209499] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-rx-captu mapping ok
[   17.238279] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-rx-playb mapping ok
[   17.278375] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-tx-captu mapping ok
[   17.300177] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-tx-playb mapping ok
[   17.394068] msm_thermal:set_enabled enabled = 0
[   17.416103] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> MultiMedia2 mapping ok
[   17.449764] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> MultiMedia6 mapping ok
[   17.457800] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> PRI_MI2S_TX_HOSTLESS mapping ok
[   17.488753] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> MultiMedia5 mapping ok
[   17.520221] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> VoiceMMode1 mapping ok
[   17.555102] mdm9640-asoc-tomtom sound.28:  snd-soc-dummy-dai <-> VoiceMMode2 mapping ok
[   17.592328] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-rx-captu mapping ok
[   17.622984] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-rx-playb mapping ok
>[   17.659020] eMBMs Tunneling Module:start
[   17.710263] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-tx-captu mapping ok
[   17.809476] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-tx-playb mapping ok
[   17.909582] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-rx-captu mapping ok
[   17.962460] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-rx-playb mapping ok
[   18.034247] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-stub-host-tx-captu mapping ok
[   18.139925] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-stub-host-tx-playb mapping ok
[   18.190093] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-q6-mi2s-prim.109 mapping ok
[   18.199357] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data0) register to IPA
[   18.221879] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data1) register to IPA
[   18.229055] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-q6-mi2s-prim.109 mapping ok
[   18.249933] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data2) register to IPA
[   18.266210] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-q6-be-afe-pcm-rx.1 mapping ok
[   18.278575] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data3) register to IPA
[   18.318512] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-q6-be-afe-pcm-tx.1 mapping ok
[   18.329473] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data4) register to IPA
[   18.335460] SysRq : Show Memory
[   18.338261] Mem-info:
[   18.340518] Normal per-cpu:
[   18.343294] CPU    0: hi:   42, btch:   7 usd:   0
[   18.348077] active_anon:1636 inactive_anon:82 isolated_anon:0
[   18.348077]  active_file:475 inactive_file:1201 isolated_file:0
[   18.348077]  unevictable:0 dirty:1 writeback:0 unstable:0
[   18.348077]  free:23207 slab_reclaimable:1167 slab_unreclaimable:2432
[   18.348077]  mapped:1644 shmem:89 pagetables:233 bounce:0
[   18.348077]  free_cma:3072
[   18.379595] Normal free:92828kB min:1804kB low:2252kB high:2704kB active_anon:6544kB inactive_anon:328kB active_file:1900kB inactive_file:4804kB unevictable:0kB isolated(anon):0kB isolated(file):0kB present:156672kB managed:120780kB mlocked:0kB dirty:4kB writeback:0kB mapped:6576kB shmem:356kB slab_reclaimable:4668kB slab_unreclaimable:9728kB kernel_stack:1528kB pagetables:932kB unstable:0kB bounce:0kB free_cma:12288kB writeback_tmp:0kB pages_scanned:0 all_unreclaimable? no
[   18.421506] lowmem_reserve[]: 0 0 0
[   18.424978] Normal: 515*4kB (UEMI) 355*8kB (UEMI) 164*16kB (UEMI) 96*32kB (UEMI) 77*64kB (UEMI) 38*128kB (UEMI) 22*256kB (UM) 19*512kB (UEM) 10*1024kB (UEM) 7*2048kB (UM) 8*4096kB (UMRC) = 93092kB
[   18.442427] 1765 total pagecache pages
[   18.446162] 0 pages in swap cache
[   18.449460] Swap cache stats: add 0, delete 0, find 0/0
[   18.454665] Free swap  = 0kB
[   18.457529] Total swap = 0kB
[   18.461616] 39168 pages of RAM
[   18.463628] 23566 free pages
[   18.466491] 4877 reserved pages
[   18.469616] 2472 slab pages
[   18.472394] 5618 pages shared
[   18.475345] 0 pages swap cached
>[   18.484960] ALX:start/load
[   18.505714] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data5) register to IPA
[   18.514450] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-pri-auxpcm.46 mapping ok
[   18.544514] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data6) register to IPA
[   18.559451] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-pri-auxpcm.46 mapping ok
[   18.567695] ipa-wan ipa_wwan_ioctl:1315 dev(rmnet_data7) register to IPA
[   18.589431] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-q6-incall-record-t mapping ok
[   18.610460] mdm9640-asoc-tomtom sound.28:  msm-stub-tx <-> qcom,msm-dai-q6-incall-record-r mapping ok
[   18.619253] Qualcomm Atheros(R) AR813x/AR815x/AR816x PCI-E Ethernet Network Driver
[   18.644307] mdm9640-asoc-tomtom sound.28:  msm-stub-rx <-> qcom,msm-dai-q6-incall-music-rx mapping ok
[   18.675248] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MCLK
[   18.698998] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MCLK -> direct -> RX_BIAS
[   18.706554] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MCLK
[   18.757153] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MCLK -> direct -> LDO_H
[   18.771364] warning: `qrngd' uses 32-bit capabilities (legacy support in use)
[   18.784782] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS1 External
[   18.818906] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS1 External -> direct -> AMIC1
[   18.827505] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for Handset Mic
[   18.848873] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route Handset Mic -> direct -> MIC BIAS1 External
[   18.857989] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS2 External
[   18.888903] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS2 External -> direct -> AMIC2
[   18.897502] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for Headset Mic
[   18.918882] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route Headset Mic -> direct -> MIC BIAS2 External
[   18.927990] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS2 External
[   18.959142] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS2 External -> direct -> AMIC3
[   18.967739] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for ANCRight Headset Mic
[   19.023632] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route ANCRight Headset Mic -> direct -> MIC BIAS2 External
[   19.059046] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS2 External
[   19.066539] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS2 External -> direct -> AMIC4
[   19.099046] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for ANCLeft Headset Mic
[   19.106626] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route ANCLeft Headset Mic -> direct -> MIC BIAS2 External
>[   19.170904] QCMAP:Init Complete
[   19.212970] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS1 External
[   19.278390] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS1 External -> direct -> DMIC1
[   19.319179] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for Digital Mic1
[   19.326151] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route Digital Mic1 -> direct -> MIC BIAS1 External
[   19.426861] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for MIC BIAS3 External
[   19.481351] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route MIC BIAS3 External -> direct -> DMIC3
[   19.539030] mdm9640-asoc-tomtom sound.28: ASoC: no source widget found for Digital Mic3
[   19.546000] mdm9640-asoc-tomtom sound.28: ASoC: Failed to add route Digital Mic3 -> direct -> MIC BIAS3 External
>[   19.722113] USB QCMAP NL IOCTL Snd GETNEIGH Succ
>[   20.020072] CND:start
>[   20.062836] USB QCMAP NL IOCTL Snd GETNEIGH Succ
[   20.272209] of_get_named_gpio_flags: can't parse gpios property
[   20.274976] sdhci_msm_vreg_init_reg: devm_regulator_get(vdd) failed. ret=-517
[   20.301590] sdhci_msm 7824900.sdhci: Regulator setup failed (-517)
[   20.369115] platform 7824900.sdhci: Driver sdhci_msm requests probe deferral
[   20.375606] platform 820000.tpiu: Driver coresight-tpiu requests probe deferral
[   20.441911] platform 1941000.qpdi: Driver coresight-qpdi requests probe deferral
>[   20.565657] mbimd: Proc start
[   20.606198] mbim_open: Open mbim driver
[   20.647659] mbim_open: Lock mbim_dev->open_excl for open
[   20.652041] mbim_open: USB cable not connected
[   20.656363] mbim_open: Exit, mbim file opened
[   22.154929] SysRq : Show Memory
[   22.157035] Mem-info:
[   22.159291] Normal per-cpu:
[   22.162071] CPU    0: hi:   42, btch:   7 usd:  38
[   22.166853] active_anon:3645 inactive_anon:85 isolated_anon:0
[   22.166853]  active_file:461 inactive_file:1332 isolated_file:0
[   22.166853]  unevictable:0 dirty:0 writeback:0 unstable:0
[   22.166853]  free:20586 slab_reclaimable:1195 slab_unreclaimable:2555
[   22.166853]  mapped:1841 shmem:92 pagetables:382 bounce:0
[   22.166853]  free_cma:1620
[   22.198371] Normal free:82344kB min:1804kB low:2252kB high:2704kB active_anon:14580kB inactive_anon:340kB active_file:1844kB inactive_file:5328kB unevictable:0kB isolated(anon):0kB isolated(file):0kB present:156672kB managed:120780kB mlocked:0kB dirty:0kB writeback:0kB mapped:7364kB shmem:368kB slab_reclaimable:4780kB slab_unreclaimable:10220kB kernel_stack:2072kB pagetables:1528kB unstable:0kB bounce:0kB free_cma:6480kB writeback_tmp:0kB pages_scanned:0 all_unreclaimable? no
[   22.240453] lowmem_reserve[]: 0 0 0
[   22.243925] Normal: 328*4kB (UEMC) 127*8kB (UEMC) 111*16kB (UEMC) 87*32kB (UEMC) 71*64kB (UEM) 36*128kB (UEMC) 21*256kB (UM) 19*512kB (UEM) 10*1024kB (UEM) 8*2048kB (UMC) 6*4096kB (UMRC) = 82344kB
[   22.261374] 1885 total pagecache pages
[   22.265108] 0 pages in swap cache
[   22.268405] Swap cache stats: add 0, delete 0, find 0/0
[   22.273612] Free swap  = 0kB
[   22.276478] Total swap = 0kB
[   22.280585] 39168 pages of RAM
[   22.282598] 21024 free pages
[   22.285461] 4877 reserved pages
[   22.288586] 2566 slab pages
[   22.291363] 7813 pages shared
[   22.294316] 0 pages swap cached
[   22.650955] store_jrd_panic_reboot: jrd_panic_reboot(before, after)=(0,1)
>[   23.185023] QCMAP:Enable mobileap
>[   23.547675] QCMAP:Enable mobileap done
>[   24.567179] test2
[   25.147440] afe_open: port_id 0x100a rate 8000
[   25.161044] afe_open: port_id 0x100b rate 8000
[   25.171258] voice_apr_register: Unable to register MVM for MODEM
[   25.188935] voice_apr_register: Unable to register CVS for MODEM
[   25.193910] voice_apr_register: Unable to register CVP for MODEM
[   25.208322] voice_get_cal: No cal data for cal 8!
[   25.212525] voice_send_cvs_register_cal_cmd: Voice_get_cal failed for cal 7!
[   25.224296] qdsp_cvp_callback: cmd = 0x11371 returned error = 0x2
[   25.230089] voice_get_cal: No cal data for cal 5!
[   25.234044] voice_send_cvp_register_cal_cmd: Voice_get_cal failed for cal 2!
[   25.241797] voice_get_cal: No cal data for cal 6!
[   25.245762] voice_send_cvp_register_vol_cal_cmd: Voice_get_cal failed for cal 3!
[   25.260118] qdsp_cvp_callback: cmd = 0x112c2 returned error = 0x1
[   27.422507] SysRq : Show Memory
[   27.424613] Mem-info:
[   27.426871] Normal per-cpu:
[   27.429649] CPU    0: hi:   42, btch:   7 usd:  41
[   27.434435] active_anon:4503 inactive_anon:85 isolated_anon:0
[   27.434435]  active_file:492 inactive_file:1917 isolated_file:0
[   27.434435]  unevictable:0 dirty:1 writeback:0 unstable:0
[   27.434435]  free:18832 slab_reclaimable:1205 slab_unreclaimable:2633
[   27.434435]  mapped:2455 shmem:92 pagetables:436 bounce:0
[   27.434435]  free_cma:1125
[   27.465954] Normal free:75328kB min:1804kB low:2252kB high:2704kB active_anon:18012kB inactive_anon:340kB active_file:1968kB inactive_file:7668kB unevictable:0kB isolated(anon):0kB isolated(file):0kB present:156672kB managed:120780kB mlocked:0kB dirty:4kB writeback:0kB mapped:9820kB shmem:368kB slab_reclaimable:4820kB slab_unreclaimable:10532kB kernel_stack:2416kB pagetables:1744kB unstable:0kB bounce:0kB free_cma:4500kB writeback_tmp:0kB pages_scanned:0 all_unreclaimable? no
[   27.508031] lowmem_reserve[]: 0 0 0
[   27.511506] Normal: 266*4kB (UEMC) 115*8kB (UEMC) 66*16kB (UEM) 51*32kB (UEM) 70*64kB (UE) 35*128kB (UEMC) 21*256kB (UC) 18*512kB (UEM) 8*1024kB (UE) 7*2048kB (UM) 6*4096kB (UMRC) = 75328kB
[   27.528347] 2503 total pagecache pages
[   27.532080] 0 pages in swap cache
[   27.535377] Swap cache stats: add 0, delete 0, find 0/0
[   27.540585] Free swap  = 0kB
[   27.543451] Total swap = 0kB
[   27.547756] 39168 pages of RAM
[   27.549767] 19337 free pages
[   27.552632] 4877 reserved pages
[   27.555756] 2640 slab pages
[   27.558536] 9286 pages shared
[   27.561487] 0 pages swap cached
[   30.345014] _usb_bam_resume_core: usb device is not initialized
[   30.351257] sps:BAM 0x08b04000 (va:0xd0bc0000) enabled: ver:0x26, number of pipes:8
[   30.493669] IPv6: ADDRCONF(NETDEV_CHANGE): rndis0: link becomes ready
[   30.499505] RNDIS_IPA NetDev pipes were connected
[   30.505515] bridge0: port 1(rndis0) entered forwarding state
[   30.510318] bridge0: port 1(rndis0) entered forwarding state
>[   30.566661] QTI:RNDIS mode
>[   30.568643] QTI:Processing LINK_UP
>[   30.583935] QTI:LINK_UP message posted
>[   30.589609] QTI:Enable mobileap
>[   30.599393] QTI:Setup TETHERED link
[   30.778458] sed (1367) used greatest stack depth: 4316 bytes left
[   30.812462] can't set rx trigger
>[   32.159325] QTI:LINK_UP Processed
>[   36.191165] QCMAP:bringup v4
>[   36.285010] QCMAP:bringup v6
>[   36.784587] QCMAP:WAN connected v4
>[   37.052608] USB Client Mac Address is 36:87:9a:9c:c5:1f
>[   37.071117] QCMAP:USB Client IP Addr 192.168.225.111
>[   44.704080] QCMAP:USB Client IP Addr fe80::3487:9aff:fe9c:c51f
[   45.528844] bridge0: port 1(rndis0) entered forwarding state
[   45.884677] SysRq : Show Memory
[   45.886781] Mem-info:
[   45.889040] Normal per-cpu:
[   45.891819] CPU    0: hi:   42, btch:   7 usd:  36
[   45.896603] active_anon:4748 inactive_anon:124 isolated_anon:0
[   45.896603]  active_file:544 inactive_file:2198 isolated_file:0
[   45.896603]  unevictable:0 dirty:1 writeback:0 unstable:0
[   45.896603]  free:18083 slab_reclaimable:1210 slab_unreclaimable:2708
[   45.896603]  mapped:2795 shmem:133 pagetables:453 bounce:0
[   45.896603]  free_cma:1048
[   45.928294] Normal free:72332kB min:1804kB low:2252kB high:2704kB active_anon:18992kB inactive_anon:496kB active_file:2176kB inactive_file:8792kB unevictable:0kB isolated(anon):0kB isolated(file):0kB present:156672kB managed:120780kB mlocked:0kB dirty:4kB writeback:0kB mapped:11180kB shmem:532kB slab_reclaimable:4840kB slab_unreclaimable:10832kB kernel_stack:2456kB pagetables:1812kB unstable:0kB bounce:0kB free_cma:4192kB writeback_tmp:0kB pages_scanned:0 all_unreclaimable? no
[   45.970461] lowmem_reserve[]: 0 0 0
[   45.973935] Normal: 335*4kB (UEMC) 100*8kB (UEMC) 49*16kB (UEMC) 43*32kB (UEMC) 71*64kB (UEC) 34*128kB (UEC) 21*256kB (UC) 19*512kB (UEMC) 9*1024kB (UEC) 7*2048kB (UC) 5*4096kB (UMR) = 72332kB
[   45.991037] 2875 total pagecache pages
[   45.994772] 0 pages in swap cache
[   45.998069] Swap cache stats: add 0, delete 0, find 0/0
[   46.003277] Free swap  = 0kB
[   46.006138] Total swap = 0kB
[   46.010456] 39168 pages of RAM
[   46.012469] 18588 free pages
[   46.015331] 4877 reserved pages
[   46.018458] 2686 slab pages
[   46.021234] 10390 pages shared
[   46.024275] 0 pages swap cached
[   48.026805] NOHZ: local_softirq_pending 08
[   48.079824] NOHZ: local_softirq_pending 08
[   48.111021] NOHZ: local_softirq_pending 08
[   48.159720] NOHZ: local_softirq_pending 08
[   48.224638] NOHZ: local_softirq_pending 08
[   48.278351] NOHZ: local_softirq_pending 08
[   48.311951] NOHZ: local_softirq_pending 08
[   48.351588] NOHZ: local_softirq_pending 08
[   51.543796] NOHZ: local_softirq_pending 08
[   52.447610] NOHZ: local_softirq_pending 08
[   65.928862] ------------[ cut here ]------------
[   65.932509] WARNING: at /home/kang.chen/hh70/ee/MDM9640/mdm9640-le-3-0_amss_standard_oem.git/apps_proc/kernel/kernel/timer.c:1143 call_timer_fn+0x14c/0x174()
[   65.946576] timer: neigh_timer_handler+0x0/0x234 preempt leak: 00000101 -> 00000102
[   65.954191] Modules linked in: alx(O)
[   65.957822] CPU: 0 PID: 0 Comm: swapper Tainted: G        W  O 3.10.49 #1
[   65.964646] [<c0014fc0>] (unwind_backtrace+0x0/0x11c) from [<c00122dc>] (show_stack+0x10/0x14)
[   65.973228] [<c00122dc>] (show_stack+0x10/0x14) from [<c0022b78>] (warn_slowpath_common+0x4c/0x68)
[   65.982168] [<c0022b78>] (warn_slowpath_common+0x4c/0x68) from [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c)
[   65.991710] [<c0022bc0>] (warn_slowpath_fmt+0x2c/0x3c) from [<c002fbf8>] (call_timer_fn+0x14c/0x174)
[   66.000822] [<c002fbf8>] (call_timer_fn+0x14c/0x174) from [<c00300b4>] (run_timer_softirq+0x230/0x260)
[   66.010118] [<c00300b4>] (run_timer_softirq+0x230/0x260) from [<c0029b34>] (__do_softirq+0x144/0x2a4)
[   66.019312] [<c0029b34>] (__do_softirq+0x144/0x2a4) from [<c0029d30>] (do_softirq+0x44/0x50)
[   66.027706] [<c0029d30>] (do_softirq+0x44/0x50) from [<c0029f78>] (irq_exit+0x74/0xc0)
[   66.035631] [<c0029f78>] (irq_exit+0x74/0xc0) from [<c000f470>] (handle_IRQ+0x64/0x80)
[   66.043529] [<c000f470>] (handle_IRQ+0x64/0x80) from [<c00086f8>] (gic_handle_irq+0x3c/0x64)
[   66.051935] unwind: Unknown symbol address c00086f8
[   66.056770] unwind: Index not found c00086f8
[   66.061052] ---[ end trace cbc00e844c4e59b5 ]---
[   69.048963] BUG: rwlock cpu recursion on CPU#0, kworker/0:3/127, cc657c14
[   69.054806] CPU: 0 PID: 127 Comm: kworker/0:3 Tainted: G        W  O 3.10.49 #1
[   69.062123] Workqueue: events neigh_periodic_work
[   69.066778] [<c0014fc0>] (unwind_backtrace+0x0/0x11c) from [<c00122dc>] (show_stack+0x10/0x14)
[   69.075408] [<c00122dc>] (show_stack+0x10/0x14) from [<c0222a34>] (do_raw_write_lock+0x60/0x88)
[   69.084086] [<c0222a34>] (do_raw_write_lock+0x60/0x88) from [<c05cc3ac>] (neigh_periodic_work+0xcc/0x1a4)
[   69.093637] [<c05cc3ac>] (neigh_periodic_work+0xcc/0x1a4) from [<c003b91c>] (process_one_work+0x278/0x414)
[   69.103266] [<c003b91c>] (process_one_work+0x278/0x414) from [<c003c4d0>] (worker_thread+0x224/0x358)
[   69.112473] [<c003c4d0>] (worker_thread+0x224/0x358) from [<c0040f6c>] (kthread+0xa0/0xac)
[   69.120720] [<c0040f6c>] (kthread+0xa0/0xac) from [<c000e5d8>] (ret_from_fork+0x14/0x3c)
[  116.676068] init_mss (372) used greatest stack depth: 3992 bytes left
[  401.983362] ipa ipa_nat_del_cmd:684 using temp memory during nat del
[  402.026136] ipa-wan qmi_filter_notify_send:619  delete UL filter rule for pipe 11
>[  421.279345] QCMAP:bringup v4
>[  421.320805] QCMAP:bringup v6
>[  424.818186] QCMAP:WAN connected v6
>[  424.844891] ipv6 connected status send
[  424.905702] device bridge0 entered promiscuous mode
[  424.914204] device rmnet_data0 entered promiscuous mode
>[  425.207980] QCMAP:WAN connected v4
[  434.347079] ipa ipa_nat_del_cmd:684 using temp memory during nat del
[  434.378137] ipa-wan qmi_filter_notify_send:619  delete UL filter rule for pipe 11
[  434.435122] ipa-wan qmi_filter_notify_send:619  delete UL filter rule for pipe 11
>[  442.880662] QCMAP:bringup v4
>[  442.927004] QCMAP:bringup v6
>[  443.327040] QCMAP:WAN connected v4
[  485.844953] ipa ipa_nat_del_cmd:684 using temp memory during nat del
[  485.875860] ipa-wan qmi_filter_notify_send:619  delete UL filter rule for pipe 11
>[  502.515610] QCMAP:bringup v4
>[  502.559167] QCMAP:bringup v6
>[  502.932502] QCMAP:WAN connected v4
>[  513.262686] QCMAP:WAN connected v6
>[  513.280118] ipv6 connected status send
[11994.100484] kworker/u2:1 (3222) used greatest stack depth: 3700 bytes left
[71464.683107] rm (24241) used greatest stack depth: 3676 bytes left
[87376.829466] kworker/u2:2 (7894) used greatest stack depth: 3620 bytes left
[173982.512063] ipa-wan ipa_wwan_ioctl:1490 [rmnet_ipa0] unsupported cmd[35591]
[173982.619669] device rmnet_ipa0 entered promiscuous mode
[174001.998771] device rmnet_ipa0 left promiscuous mode
[180487.444688] qdsp_cvp_callback: cmd = 0x1307a returned error = 0x9
[180487.451577] qdsp_cvp_callback: cmd = 0x1307c returned error = 0x9
[180487.457988] qdsp_cvs_callback: cmd = 0x1307e returned error = 0x9
[180487.464477] qdsp_cvp_callback: cmd = 0x11372 returned error = 0x9
[180612.015340] core_app (1219) used greatest stack depth: 3100 bytes left
[180612.253824] store_jrd_panic_reboot: jrd_panic_reboot(before, after)=(1,1)
[180613.282280] _gpio_request: gpio-1007 (sysfs) status -16
[180613.286556] export_store: status -16
[180613.296596] _gpio_request: gpio-1006 (sysfs) status -16
[180613.300977] export_store: status -16
[180613.308228] _gpio_request: gpio-1005 (sysfs) status -16
[180613.312658] export_store: status -16
[180613.320022] _gpio_request: gpio-1004 (sysfs) status -16
[180613.324297] export_store: status -16
>[180613.331773] test2
```

### `/proc/cpuinfo`

```
processor	: 0
model name	: ARMv7 Processor rev 5 (v7l)
BogoMIPS	: 26.81
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 5

processor	: 1
model name	: ARMv7 Processor rev 5 (v7l)
BogoMIPS	: 26.81
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 5

processor	: 2
model name	: ARMv7 Processor rev 5 (v7l)
BogoMIPS	: 26.81
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 5

processor	: 3
model name	: ARMv7 Processor rev 5 (v7l)
BogoMIPS	: 26.81
Features	: swp half thumb fastmult vfp edsp neon vfpv3 tls vfpv4 idiva idivt vfpd32 lpae evtstrm 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 5

Hardware	: Qualcomm (Flattened Device Tree)
Revision	: 0000
Serial		: 0000000000000000
```
### `/etc/fw_env.config`

```
/dev/mtd5 0x0 0x00010000 0x00010000 1
```

### `/proc/meminfo`

```
MemTotal:         236232 kB
MemFree:           72924 kB
MemAvailable:     114784 kB
Buffers:            7328 kB
Cached:            28816 kB
SwapCached:            0 kB
Active:            85408 kB
Inactive:          16576 kB
Active(anon):      66292 kB
Inactive(anon):      124 kB
Active(file):      19116 kB
Inactive(file):    16452 kB
Unevictable:           0 kB
Mlocked:               0 kB
HighTotal:             0 kB
HighFree:              0 kB
LowTotal:         236232 kB
LowFree:           72924 kB
SwapTotal:             0 kB
SwapFree:              0 kB
Dirty:                 0 kB
Writeback:             0 kB
AnonPages:         65892 kB
Mapped:             4216 kB
Shmem:               576 kB
Slab:              43744 kB
SReclaimable:      13948 kB
SUnreclaim:        29796 kB
KernelStack:         848 kB
PageTables:          592 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:      118116 kB
Committed_AS:      99964 kB
VmallocTotal:     761856 kB
VmallocUsed:       19080 kB
VmallocChunk:     689636 kB

```

### `/proc/consoles`

```
ttyMSM0              -W- (EC p  )  251:0
```

### `/proc/version`

```
Linux version 3.14.43 (kang.chen@TctSwd) (gcc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.01 unknown) ) #31 SMP PREEMPT Sat Dec 15 15:11:46 CST 2018
```

### `/proc/cmdline`

```
rootwait clk_ignore_unused
```

### `/proc/modules`

```
shortcut_fe_cm 6083 0 - Live 0xbf914000
iptable_nat 2176 1 - Live 0xbf910000
rndis_host 6012 0 - Live 0xbf90b000
pppoe 10218 0 - Live 0xbf904000
nf_nat_pptp 3002 0 - Live 0xbf900000
nf_nat_ipv4 2500 1 iptable_nat, Live 0xbf8fc000
nf_nat_amanda 813 0 - Live 0xbf8f8000
nf_conntrack_pptp 6191 1 nf_nat_pptp, Live 0xbf8f3000
nf_conntrack_ipv4 6203 8 - Live 0xbf8ee000
nf_conntrack_amanda 1732 1 nf_nat_amanda, Live 0xbf8ea000
ipt_MASQUERADE 1575 1 - Live 0xbf8e6000
ebtable_nat 1092 0 - Live 0xbf8e2000
ebtable_filter 1097 0 - Live 0xbf8de000
ebtable_broute 897 0 - Live 0xbf8da000
cdc_ether 5516 1 rndis_host, Live 0xbf8d5000
xt_time 1618 0 - Live 0xbf8d1000
xt_tcpudp 2328 19 - Live 0xbf8cd000
xt_tcpmss 990 0 - Live 0xbf8c9000
xt_string 828 0 - Live 0xbf8c5000
xt_statistic 877 0 - Live 0xbf8c1000
xt_state 805 0 - Live 0xbf8bd000
xt_recent 6784 0 - Live 0xbf8b8000
xt_quota 813 0 - Live 0xbf8b4000
xt_pkttype 663 0 - Live 0xbf8b0000
xt_physdev 1376 0 - Live 0xbf8ac000
xt_owner 821 0 - Live 0xbf8a8000
xt_nat 1281 0 - Live 0xbf8a4000
xt_multiport 1804 0 - Live 0xbf8a0000
xt_mark 732 0 - Live 0xbf89c000
xt_mac 655 0 - Live 0xbf898000
xt_limit 1061 20 - Live 0xbf894000
xt_length 793 0 - Live 0xbf890000
xt_hl 914 0 - Live 0xbf88c000
xt_helper 916 0 - Live 0xbf888000
xt_ecn 1384 0 - Live 0xbf884000
xt_dscp 1134 0 - Live 0xbf880000
xt_conntrack 2324 10 - Live 0xbf87c000
xt_connmark 1268 0 - Live 0xbf878000
xt_connlimit 2465 0 - Live 0xbf874000
xt_connbytes 1349 0 - Live 0xbf870000
xt_comment 535 63 - Live 0xbf86c000
xt_addrtype 2060 0 - Live 0xbf868000
xt_TCPMSS 2496 4 - Live 0xbf864000
xt_REDIRECT 1397 0 - Live 0xbf860000
xt_LOG 9380 0 - Live 0xbf85a000
xt_HL 1364 0 - Live 0xbf856000
xt_DSCP 1518 0 - Live 0xbf852000
xt_CT 2709 0 - Live 0xbf84e000
xt_CLASSIFY 624 0 - Live 0xbf84a000
usbserial 23260 0 - Live 0xbf83f000
usbnet 20541 2 rndis_host,cdc_ether, Live 0xbf835000
usblp 9901 0 - Live 0xbf82f000
ts_kmp 1234 5 - Live 0xbf82b000
ts_fsm 2518 0 - Live 0xbf827000
ts_bm 1422 0 - Live 0xbf823000
pppox 1259 1 pppoe, Live 0xbf81f000
ppp_async 5965 0 - Live 0xbf81a000
nf_nat_tftp 625 0 - Live 0xbf816000
nf_nat_snmp_basic 6695 0 - Live 0xbf811000
nf_nat_sip 6699 0 - Live 0xbf80c000
nf_nat_rtsp 4550 0 - Live 0xbf807000
nf_nat_proto_gre 1315 1 nf_nat_pptp, Live 0xbf803000
nf_nat_irc 1182 0 - Live 0xbf7ff000
nf_nat_h323 6569 0 - Live 0xbf7f6000
nf_nat_ftp 1484 0 - Live 0xbf7f2000
nf_nat 9009 14 iptable_nat,nf_nat_pptp,nf_nat_ipv4,nf_nat_amanda,ipt_MASQUERADE,xt_nat,xt_REDIRECT,nf_nat_tftp,nf_nat_sip,nf_nat_rtsp,nf_nat_proto_gre,nf_nat_irc,nf_nat_h323,nf_nat_ftp, Live 0xbf7eb000
nf_defrag_ipv4 940 1 nf_conntrack_ipv4, Live 0xbf7e7000
nf_conntrack_tftp 3153 1 nf_nat_tftp, Live 0xbf7e3000
nf_conntrack_snmp 764 1 nf_nat_snmp_basic, Live 0xbf7df000
nf_conntrack_sip 16961 1 nf_nat_sip, Live 0xbf7d7000
nf_conntrack_rtsp 6144 1 nf_nat_rtsp, Live 0xbf7d2000
nf_conntrack_proto_gre 4694 1 nf_conntrack_pptp, Live 0xbf7cd000
nf_conntrack_irc 3247 1 nf_nat_irc, Live 0xbf7c9000
nf_conntrack_h323 38963 1 nf_nat_h323, Live 0xbf7bc000
nf_conntrack_ftp 7503 1 nf_nat_ftp, Live 0xbf7b7000
nf_conntrack_broadcast 821 1 nf_conntrack_snmp, Live 0xbf7b3000
iptable_raw 754 1 - Live 0xbf7ab000
iptable_mangle 928 1 - Live 0xbf7a7000
iptable_filter 788 1 - Live 0xbf7a3000
ipt_REJECT 1842 2 - Live 0xbf79f000
ipt_ECN 1376 0 - Live 0xbf79b000
ip_tables 9791 4 iptable_nat,iptable_raw,iptable_mangle,iptable_filter, Live 0xbf795000
ebtables 14095 3 ebtable_nat,ebtable_filter,ebtable_broute, Live 0xbf78e000
ebt_vlan 1734 0 - Live 0xbf78a000
ebt_stp 1816 0 - Live 0xbf786000
ebt_redirect 838 0 - Live 0xbf782000
ebt_pkttype 644 0 - Live 0xbf77e000
ebt_mark_m 694 0 - Live 0xbf77a000
ebt_mark 718 0 - Live 0xbf776000
ebt_limit 972 0 - Live 0xbf772000
ebt_among 2028 0 - Live 0xbf76e000
ebt_802_3 788 0 - Live 0xbf76a000
crc_ccitt 1003 1 ppp_async, Live 0xbf766000
fuse 60269 0 - Live 0xbf751000
sch_teql 3904 0 - Live 0xbf74d000
sch_tbf 5095 0 - Live 0xbf748000
sch_sfq 7870 0 - Live 0xbf743000
sch_red 4368 0 - Live 0xbf73e000
sch_prio 3219 0 - Live 0xbf73a000
sch_htb 11594 0 - Live 0xbf734000
sch_gred 5816 0 - Live 0xbf72f000
sch_dsmark 5602 0 - Live 0xbf72a000
sch_codel 4056 0 - Live 0xbf726000
em_text 1322 0 - Live 0xbf722000
em_nbyte 775 0 - Live 0xbf71e000
em_meta 6620 0 - Live 0xbf719000
em_cmp 821 0 - Live 0xbf715000
cls_basic 3080 0 - Live 0xbf711000
act_police 3038 0 - Live 0xbf70d000
act_ipt 2538 0 - Live 0xbf709000
act_connmark 994 0 - Live 0xbf705000
act_skbedit 1694 0 - Live 0xbf701000
act_mirred 2422 0 - Live 0xbf6fd000
em_u32 629 0 - Live 0xbf6f9000
cls_u32 5526 0 - Live 0xbf6f4000
cls_tcindex 5694 0 - Live 0xbf6ef000
cls_flow 4913 0 - Live 0xbf6ea000
cls_route 4825 0 - Live 0xbf6e5000
cls_fw 3221 0 - Live 0xbf6e1000
sch_hfsc 11643 0 - Live 0xbf6db000
sch_ingress 1196 0 - Live 0xbf6d7000
essedma 30449 0 - Live 0xbf6cb000
ip6t_REJECT 3116 2 - Live 0xbf6c7000
ip6t_rt 4124 0 - Live 0xbf6c2000
ip6t_hbh 2678 0 - Live 0xbf6be000
ip6t_mh 1068 0 - Live 0xbf6ba000
ip6t_ipv6header 1136 0 - Live 0xbf6b6000
ip6t_frag 2832 0 - Live 0xbf6b2000
ip6t_eui64 754 0 - Live 0xbf6ae000
ip6t_ah 2172 0 - Live 0xbf6aa000
ip6table_raw 692 1 - Live 0xbf6a6000
ip6table_mangle 1090 1 - Live 0xbf6a2000
ip6table_filter 726 1 - Live 0xbf69e000
ip6_tables 8829 3 ip6table_raw,ip6table_mangle,ip6table_filter, Live 0xbf698000
x_tables 10362 64 ipt_MASQUERADE,xt_time,xt_tcpudp,xt_tcpmss,xt_string,xt_statistic,xt_state,xt_recent,xt_quota,xt_pkttype,xt_physdev,xt_owner,xt_nat,xt_multiport,xt_mark,xt_mac,xt_limit,xt_length,xt_hl,xt_helper,xt_ecn,xt_dscp,xt_conntrack,xt_connmark,xt_connlimit,xt_connbytes,xt_comment,xt_addrtype,xt_TCPMSS,xt_REDIRECT,xt_LOG,xt_HL,xt_DSCP,xt_CT,xt_CLASSIFY,iptable_raw,iptable_mangle,iptable_filter,ipt_REJECT,ipt_ECN,ip_tables,ebtables,ebt_vlan,ebt_stp,ebt_redirect,ebt_pkttype,ebt_mark_m,ebt_mark,ebt_limit,ebt_among,ebt_802_3,act_ipt,ip6t_REJECT,ip6t_rt,ip6t_hbh,ip6t_mh,ip6t_ipv6header,ip6t_frag,ip6t_eui64,ip6t_ah,ip6table_raw,ip6table_mangle,ip6table_filter,ip6_tables, Live 0xbf691000
nf_conntrack_ipv6 6500 3 - Live 0xbf68c000
nf_defrag_ipv6 15825 1 nf_conntrack_ipv6, Live 0xbf685000
qca_mcs 40081 0 - Live 0xbf677000
msdos 5364 0 - Live 0xbf672000
ifb 2810 0 - Live 0xbf66e000
mem_manager 5212 0 - Live 0xbf2f0000 (P)
qca_nss_drv 272069 0 - Live 0xbf2a3000
qca_nss_gmac 57912 1 qca_nss_drv, Live 0xbf28e000
tun 15567 0 - Live 0xbf286000
qca_ssdk 841272 0 - Live 0xbf193000
ppp_generic 22408 4 pppoe,pppox,ppp_async,qca_ssdk, Live 0xbf189000
slhc 3870 1 ppp_generic, Live 0xbf185000
vfat 7670 0 - Live 0xbf180000
fat 42126 2 msdos,vfat, Live 0xbf170000
ntfs 78636 0 - Live 0xbf158000
cifs 180931 3 - Live 0xbf123000
qrfs 32498 1 qca_ssdk, Live 0xbf117000
nf_conntrack 53963 38 shortcut_fe_cm,iptable_nat,nf_nat_pptp,nf_nat_ipv4,nf_nat_amanda,nf_conntrack_pptp,nf_conntrack_ipv4,nf_conntrack_amanda,ipt_MASQUERADE,xt_state,xt_helper,xt_conntrack,xt_connmark,xt_connlimit,xt_connbytes,xt_DSCP,xt_CT,nf_nat_tftp,nf_nat_snmp_basic,nf_nat_sip,nf_nat_rtsp,nf_nat_irc,nf_nat_h323,nf_nat_ftp,nf_nat,nf_conntrack_tftp,nf_conntrack_snmp,nf_conntrack_sip,nf_conntrack_rtsp,nf_conntrack_proto_gre,nf_conntrack_irc,nf_conntrack_h323,nf_conntrack_ftp,nf_conntrack_broadcast,act_connmark,nf_conntrack_ipv6,qca_ssdk,qrfs, Live 0xbf103000
nls_utf8 890 0 - Live 0xbf0ff000
nls_iso8859_1 2954 2 - Live 0xbf0fb000
nls_cp437 4486 0 - Live 0xbf0f6000
shortcut_fe_ipv6 68295 1 shortcut_fe_cm, Live 0xbf0dd000
shortcut_fe 66917 2 shortcut_fe_cm,qca_ssdk, Live 0xbf0c9000
qcrypto 40176 0 - Live 0xbf0bb000
md5 1376 1 - Live 0xbf0b7000
hmac 2208 1 - Live 0xbf0b3000
des_generic 17246 1 qcrypto, Live 0xbf0ab000
usb_storage 36368 0 - Live 0xbf09e000
xhci_hcd 112006 0 - Live 0xbf07d000
dwc3 13529 0 - Live 0xbf076000
dwc3_qcom 2647 0 - Live 0xbf072000
dwc3_ipq40xx 2408 0 - Live 0xbf06e000
phy_qcom_ssusb 4184 0 - Live 0xbf069000
phy_qcom_hsusb 4500 0 - Live 0xbf064000
phy_qca_uniphy 4146 2 - Live 0xbf05f000
phy_qca_baldur 2408 2 - Live 0xbf05b000
ehci_platform 2708 0 - Live 0xbf057000
ehci_hcd 49103 1 ehci_platform, Live 0xbf047000
sd_mod 24570 0 - Live 0xbf03d000
button_hotplug 2790 0 - Live 0xbf039000
usbcore 141353 9 rndis_host,cdc_ether,usbserial,usbnet,usblp,usb_storage,xhci_hcd,ehci_platform,ehci_hcd, Live 0xbf00d000
nls_base 4922 8 vfat,fat,ntfs,cifs,nls_utf8,nls_iso8859_1,nls_cp437,usbcore, Live 0xbf008000
usb_common 1488 2 dwc3,usbcore, Live 0xbf004000
mii 3184 1 usbnet, Live 0xbf000000
```

### `/proc/mounts`

```
rootfs / rootfs rw 0 0
/dev/root /rom squashfs ro,relatime 0 0
proc /proc proc rw,noatime 0 0
sysfs /sys sysfs rw,noatime 0 0
tmpfs /tmp tmpfs rw,nosuid,nodev,noatime 0 0
/dev/mtdblock10 /overlay jffs2 rw,noatime 0 0
overlayfs:/overlay / overlayfs rw,noatime,lowerdir=/,upperdir=/overlay 0 0
tmpfs /dev tmpfs rw,relatime,size=512k,mode=755 0 0
devpts /dev/pts devpts rw,relatime,mode=600 0 0
debugfs /sys/kernel/debug debugfs rw,noatime 0 0
/dev/mtdblock12 /jrd-resource jffs2 rw,relatime 0 0
//192.168.225.1/shared_rom /cache cifs rw,relatime,vers=1.0,cache=strict,domain=WORKGROUP,uid=0,noforceuid,gid=0,noforcegid,addr=192.168.225.1,unix,posixpaths,serverino,acl,rsize=1048576,wsize=65536,actimeo=1 0 0
//192.168.225.1/ipq_res /ipq-resource cifs rw,relatime,vers=1.0,cache=strict,domain=WORKGROUP,uid=0,noforceuid,gid=0,noforcegid,addr=192.168.225.1,unix,posixpaths,serverino,acl,rsize=1048576,wsize=65536,actimeo=1 0 0
```

### `/proc/mtd`

```
dev:    size   erasesize  name
mtd0: 00040000 00010000 "0:SBL1"
mtd1: 00020000 00010000 "0:MIBIB"
mtd2: 00060000 00010000 "0:QSEE"
mtd3: 00010000 00010000 "0:CDT"
mtd4: 00010000 00010000 "0:DDRPARAMS"
mtd5: 00010000 00010000 "0:APPSBLENV"
mtd6: 00080000 00010000 "0:APPSBL"
mtd7: 00010000 00010000 "0:ART"
mtd8: 003e0000 00010000 "0:HLOS"
mtd9: 00980000 00010000 "rootfs"
mtd10: 00080000 00010000 "rootfs_data"
mtd11: 00020000 00010000 "0:OEM"
mtd12: 00100000 00010000 "0:JRDRESOUCE"
```

### `/proc/partitions`

```
major minor  #blocks  name

  31        0        256 mtdblock0
  31        1        128 mtdblock1
  31        2        384 mtdblock2
  31        3         64 mtdblock3
  31        4         64 mtdblock4
  31        5         64 mtdblock5
  31        6        512 mtdblock6
  31        7         64 mtdblock7
  31        8       3968 mtdblock8
  31        9       9728 mtdblock9
  31       10        512 mtdblock10
  31       11        128 mtdblock11
  31       12       1024 mtdblock12
```

### `/proc/devices`

```
Character devices:
  1 mem
  4 ttyS
  5 /dev/tty
  5 /dev/console
  5 /dev/ptmx
 10 misc
 13 input
 29 fb
 89 i2c
 90 mtd
108 ppp
116 alsa
128 ptm
136 pts
180 usb
188 ttyUSB
189 usb_device
247 sfe_ipv6
248 sfe_ipv4
249 ttyQHS
250 ttyHS
251 ttyMSM
252 watchdog
253 rtc
254 msm_sps

Block devices:
259 blkext
  8 sd
 31 mtdblock
 65 sd
 66 sd
 67 sd
 68 sd
 69 sd
 70 sd
 71 sd
128 sd
129 sd
130 sd
131 sd
132 sd
133 sd
134 sd
135 sd
179 mmc
```

### `/proc/diskstats`

```
  31       0 mtdblock0 0 0 0 0 0 0 0 0 0 0 0
  31       1 mtdblock1 0 0 0 0 0 0 0 0 0 0 0
  31       2 mtdblock2 0 0 0 0 0 0 0 0 0 0 0
  31       3 mtdblock3 0 0 0 0 0 0 0 0 0 0 0
  31       4 mtdblock4 0 0 0 0 0 0 0 0 0 0 0
  31       5 mtdblock5 0 0 0 0 0 0 0 0 0 0 0
  31       6 mtdblock6 0 0 0 0 0 0 0 0 0 0 0
  31       7 mtdblock7 9 22 248 260 0 0 0 0 0 230 260
  31       8 mtdblock8 0 0 0 0 0 0 0 0 0 0 0
  31       9 mtdblock9 142 7134 14552 13760 0 0 0 0 0 11800 13760
  31      10 mtdblock10 0 0 0 0 0 0 0 0 0 0 0
  31      11 mtdblock11 0 0 0 0 0 0 0 0 0 0 0
  31      12 mtdblock12 0 0 0 0 0 0 0 0 0 0 0
   8       0 sda 0 0 0 0 0 0 0 0 0 0 0
   8      16 sdb 0 0 0 0 0 0 0 0 0 0 0
```

### `/proc/iomem`

```
00022000-0002213f : /soc/rng@0x00022000
00090000-00090063 : /soc/mdio@90000
00098000-000987ff : psgmii_mem
0009a000-0009a7ff : phy_base
000a6000-000a603f : phy_base
000a8000-000a803f : phy_base
004ab000-004ab003 : /soc/restart@4ab000
01000000-012fffff : /soc/pinctrl@0x01000000
01800000-0185ffff : /soc/clock-controller@1800000
01949000-019490ff : /soc/tcsr@1949000
0194b000-0194b0ff : /soc/tcsr@194b000
01953000-01953fff : /soc/ess_tcsr@1953000
01957000-019570ff : /soc/tcsr@1957000
06000000-06007fff : /soc/usb2@6000000/dwc3@6000000
  06000000-06007fff : xhci-hcd
0600c100-060f7fff : /soc/usb2@6000000/dwc3@6000000
060f8800-060f88ff : qscratch_base
078af000-078af1ff : msm_serial_hsl
078b5000-078b55ff : spi_qsd
08a00000-08a07fff : /soc/usb3@8a00000/dwc3@8a00000
  08a00000-08a07fff : xhci-hcd
08a0c100-08af7fff : /soc/usb3@8a00000/dwc3@8a00000
08af8800-08af88ff : qscratch_base
0b017000-0b01703f : /soc/watchdog@b017000
0c000000-0c07ffff : switch_mem
0c080000-0c087fff : /soc/edma@c080000
80000000-86ffffff : System RAM
  80208000-807eedb7 : Kernel code
  8081c000-8091000f : Kernel data
88000000-8fffffff : System RAM
```

### `/etc/config/ubootenv`

```
config ubootenv
	option dev '/dev/mtd5'
	option offset '0x0'
	option envsize '0x00010000'
	option secsize '0x00010000'
	option numsec '1'
```