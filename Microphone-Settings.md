The microphone of the AudioMoth is powered up and enabled using the function below.

    void AudioMoth_enableMicrophone(uint32_t gain, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

Understanding how to set these arguments requires some knowledge of the hardware configuration of the AudioMoth device.

> **Gain**: This is the most straightforward. The analogue microphone signal is passed through a 2-stage amplifier whose gain can be controlled via software. The gain setting should be between 0 and 4 inclusive, with the default value being 2.

> **Clock Divider**: The ADC clock is derived from the main system clock (either the external 48MHz crystal oscillator or any of the internal RC oscillator bands) divided by a constant factor (from 1 to 128). The ADC clock determines the rate at which ADC conversion takes place and the maximum ADC clock speed is 14MHz.

> **Acquisition Cycles**: Before the ADC conversion takes place, the ADC must capture the input voltage on the ADC. The duration of this capture is determined by this argument. The acquisition time can take values of 1, 2, 4, 8 and 16. The minimum acquisition time is 1 cycle is generally too short to capture good quality audio. In our default application we use an acquisition time of 16 cycles.

> **Oversample Rate**: A single ADC conversion results in a 12 bit two's complement sample. It is possible to oversample in hardware from 1 to 128 times (restricted to 2^n values) with each multiple add another bit to the ADC precision up to a maximum of 16 bits. 

The arguments above give rise to a maximum possible sample rate:

    Maximum Sample Rate = (2 + OverSample Rate * (Acquisition Cycles + 12)) / (Clock Frequency / Clock Divider)

The application should ensure that the sample rate requested in the `AudioMoth_startMicrophoneSamples` call is less than this value.

    uint32_t AudioMoth_calculateSampleRate(uint32_t frequency, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

The transfer of microphone samples can then be configured to use either direct interrupts on the completion of each ADC conversion, or using direct memory transfer to transfer a number of samples into memory. The latter uses ping-pong buffering by default and is initialised with pointers to the primary and secondary buffers, and the number of samples in each transfer (maximum 1024).

    void AudioMoth_initialiseMicrophoneInterupts(void);

    void AudioMoth_initialiseDirectMemoryAccess(int16_t *primaryBuffer, int16_t *secondaryBuffer, uint16_t numberOfSamples);

The actual collection of microphone samples is started with the function below which uses a timer to generate samples at the specified sample rate. 

    void AudioMoth_startMicrophoneSamples(uint32_t sampleRate);

Finally, the microphone can be disabled and powered down using the function below.

    void AudioMoth_disableMicrophone(void);


    .clockDivider = 4,
    .acquisitionCycles = 16,
    .oversampleRate = 1,
    .sampleRate = 384000,

    clockDivider: 4,
    acquisitionCycles: 16,
    oversampleRate: 1,
    sampleRate: 256000,
    sampleRateDivider: 8,