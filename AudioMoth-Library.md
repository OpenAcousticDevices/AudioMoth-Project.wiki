The AudioMoth library is defined in `audioMoth.h`. The library defines a number of constants and enumerations, and a large number of function prototypes that allow complete control of the AudioMoth hardware.

### Definitions

AudioMoth incorporates a 256KB external SRAM chip, connected to the Wonder Gecko micro-controller through its External Bus Interface (EBI). This external memory is mapped to a specific location in the Wonder Gecko address space and can accessed directly from within the application C code.

    #define AM_EXTERNAL_SRAM_START_ADDRESS         0x80000000

    #define AM_EXTERNAL_SRAM_SIZE_IN_BYTES         (256 * 1024)

The back-up domain of the Wonder Gecko supports 512 bytes of SRAM which are persistent across power-down. The AudioMoth reserves 32 of these for internal use, and the rest are free for applications to use. 

    #define AM_BACKUP_DOMAIN_START_ADDRESS         0x40081120

    #define AM_BACKUP_DOMAIN_SIZE_IN_BYTES         480

Each AudioMoth has a unique ID which is mapped to an 8-byte memory location and can be used by applications to uniquely identify devices.

    #define AM_UNIQUE_ID_START_ADDRESS             0xFE081F0

    #define AM_UNIQUE_ID_SIZE_IN_BYTES             8

### Enumerations

The AudioMoth library defines a number of enumerations that are used by subsequent functions to query the state of the device and to set the clock source.

    typedef enum {AM_SWITCH_CUSTOM, AM_SWITCH_DEFAULT, AM_SWITCH_USB, AM_SWITCH_NONE} AM_switchPosition_t;

    typedef enum {AM_HFRCO_1MHZ, AM_HFRCO_7MHZ, AM_HFRCO_11MHZ, AM_HFRCO_14MHZ, AM_HFRCO_21MHZ, AM_HFRCO_28MHZ, AM_HFXO} AM_clockFrequency_t;

    typedef enum {AM_BATTERY_LOW, AM_BATTERY_3V6, AM_BATTERY_3V7, AM_BATTERY_3V8, AM_BATTERY_3V9, AM_BATTERY_4V0, AM_BATTERY_4V1, AM_BATTERY_4V2, AM_BATTERY_4V3, AM_BATTERY_4V4, AM_BATTERY_4V5, AM_BATTERY_4V6, AM_BATTERY_4V7, AM_BATTERY_4V8, AM_BATTERY_4V9, AM_BATTERY_FULL } AM_batteryState_t;

### Interrupt Handlers

AudioMoth applications are required to handle a number of interrupts. The simplest of these is an interrupt that triggers whenever the switch position is changed.

    extern void AudioMoth_handleSwitchInterrupt(void);

Depending on how the microphone is configured the AudioMoth application may need to handle interrupts on the completion of each microphone ADC conversion.

    extern void AudioMoth_handleMicrophoneInterrupt(int16_t sample);

Alternatively AudioMoth can be configured to transfer microphone samples directly to memory under direct memory access (DMA). An interrupt is triggered each time either the primary or secondary buffer is filled. The default operation mode is a ping-pong buffer in which case the interrupt does not have to set `nextBuffer`. However, if other buffer configurations are required, `nextBuffer` should be set to start address of the next buffer to fill.

    extern void AudioMoth_handleDirectMemoryAccessInterrupt(bool isPrimaryBuffer, int16_t **nextBuffer);

### USB Message Handlers

The AudioMoth library automatically handles a number of USB messages. These include setting the time, requesting the time, requesting the battery state, and requesting the unique ID of the device. Applications can define their own USB message formats in addition to these and must handle the following two requests.

    extern void AudioMoth_usbApplicationPacketRequested(uint32_t messageType, uint8_t *transmitBuffer, uint32_t size);

    extern void AudioMoth_usbApplicationPacketReceived(uint32_t messageType, uint8_t *receiveBuffer, uint8_t *transmitBuffer, uint32_t size);

### USB Device Initialisation

The first thing that AudioMoth applications should do is call `AudioMoth_initialise` to set up the hardware and configure the clocks.

    void AudioMoth_initialise(void);

To reduce energy consumption, it is common for AudioMoth applications to use the real time clock to enter a power-down state between activities. Applications can use 'AudioMoth_isInitialPowerUp' determine whether the device has just powered up from one of these power-down periods, or from an external reset (due to initially fitting batteries or a watchdog reset).

    bool AudioMoth_isInitialPowerUp(void);

### Clock control

AudioMoth can use a range of different clock sources. The most accurate is the external 48MHz crystal that can be enabled, selected or disabled, using the functions below. This is enabled and selected automatically by the `AudioMoth_initialise` function.

    void AudioMoth_enableHFXO(void);

    void AudioMoth_selectHFXO(void);

    void AudioMoth_disableHFXO(void);

AudioMoth also supports an internal RC oscillator which can be operated in six different frequency bands. These are enabled, selected and disabled, using the functions below. Note that when changing clock source, it is necessary to select the new clock source, before disabling the existing one.

    void AudioMoth_enableHFRCO(AM_clockFrequency_t frequency);

    void AudioMoth_selectHFRCO(void);

    void AudioMoth_disableHFRCO(void);

The internal RC oscillator can be tuned over a small range (typically +/- 5%) and can be calibrated against the  external 48MHz crystal. The can be performed automatically using the function below. 

    void AudioMoth_calibrateHFRCO(uint32_t frequency);

Calibration of the internal RC oscillator is most often required to achieve specific microphone sample rate. The frequency of any particular frequency band can be retrieved using the `AudioMoth_getClockFrequency` function.

    uint32_t AudioMoth_getClockFrequency(AM_clockFrequency_t frequency);

### External SRAM Control

The external SRAM may not be necessary in all applications and is disabled and powered down by default. It may be enabled and then disabled as required.

    void AudioMoth_enableExternalSRAM(void);

    void AudioMoth_disableExternalSRAM(void);


### Microphone samples

dads

    void AudioMoth_enableMicrophone(uint32_t gain, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

dads ds fads

    void AudioMoth_initialiseMicrophoneInterupts(void);

    void AudioMoth_initialiseDirectMemoryAccess(int16_t *primaryBuffer, int16_t *secondaryBuffer, uint16_t numberOfSamples);

dsafdsa df sad

    uint32_t AudioMoth_calculateSampleRate(uint32_t frequency, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

dfa df ads

    void AudioMoth_startMicrophoneSamples(uint32_t sampleRate);

adfda dasd

    void AudioMoth_disableMicrophone(void);

### USB

The `AudioMoth_handleUSB` functions handles all communication with the host computer. The AudioMoth library automatically handles request to set the time, read the time, read the battery state, and read the unique ID of the device. If the AudioMoth device is not connected to a USB host, it will enter a low power state until it is reconnected USB being connected. The function will return immediately if the switch is not in the 'USB' and will block until the switch moved away from 'USB'

    void AudioMoth_handleUSB(void);

### Backup Domain

    uint32_t AudioMoth_retreiveFromBackupDomain(uint32_t register);

    void AudioMoth_storeInBackupDomain(uint32_t register, uint32_t value);

### Time

    uint32_t AudioMoth_getTime(void);

    bool AudioMoth_hasTimeBeenSet(void);

    void AudioMoth_setTime(uint32_t time);

### Watch Dog Timer

    void AudioMoth_startWatchdog(void);

    void AudioMoth_stopWatchdog(void);

    void AudioMoth_feedWatchdog(void);

    bool AudioMoth_hasWatchdogResetOccured(void);

### Battery State Monitoring

    AM_batteryState_t AudioMoth_getBatteryState();

### Switch Position Monitoring

    AM_switchPosition_t AudioMoth_getSwitchPosition();

### Busy delay

    void AudioMoth_delay(uint16_t milliseconds);

### Sleep and Power Down

    void AudioMoth_sleep();

    void AudioMoth_powerDown();

    void AudioMoth_powerDownAndWake(uint32_t seconds, bool synchronised);

### LED Control

    void AudioMoth_setRedLED(bool state);

    void AudioMoth_setBothLED(bool state);

    void AudioMoth_setGreenLED(bool state);

### File System

    bool AudioMoth_enableFileSystem();
    void AudioMoth_disableFileSystem();

    bool AudioMoth_openFile(char *filename);
    bool AudioMoth_appendFile(char *filename);

    bool AudioMoth_seekInFile(uint32_t position);
    bool AudioMoth_writeToFile(void *bytes, uint16_t bytesToWrite);

    bool AudioMoth_renameFile(char *originalFilename, char *newFilename);

    bool AudioMoth_closeFile();