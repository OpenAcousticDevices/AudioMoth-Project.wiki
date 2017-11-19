The microphone of the AudioMoth is powered up and enabled using the `AudioMoth_enableMicrophone` function below.

    void AudioMoth_enableMicrophone(uint32_t gain, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

The latter three argument, along with the main clock frequency, determines the maximum possible sampling rate of the device - `sampleRate = (2 + (acquisitionCycles + 12) * overSampleRate) / (frequency / clockDivider)`. A utility function calculates this within applications.

    uint32_t AudioMoth_calculateSampleRate(uint32_t frequency, uint32_t clockDivider, uint32_t acquisitionCycles, uint32_t oversampleRate);

The transfer of microphone samples can then be configured to use either direct interrupts on the completion of each ADC conversion, or using direct memory transfer to transfer a number of samples into memory. The latter uses ping-pong buffering by default and is initialised with pointers to the primary and secondary buffers, and the number of samples in each transfer (maximum 1024).

    void AudioMoth_initialiseMicrophoneInterupts(void);

    void AudioMoth_initialiseDirectMemoryAccess(int16_t *primaryBuffer, int16_t *secondaryBuffer, uint16_t numberOfSamples);

The actual collection of microphone samples is started with the function below which uses a timer to generate samples at the specified sample rate. 

    void AudioMoth_startMicrophoneSamples(uint32_t sampleRate);

Finally, the microphone can be disabled and powered down using the function below.

    void AudioMoth_disableMicrophone(void);
