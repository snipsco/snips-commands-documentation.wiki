## Overview

Snips Commands is a lightweight voice recognition software designed for constrained environments (Arm Cortex-M family).

This software supports wake word detection and voice commands detection. Different behaviours can be setup:
- `Wakeword Only`: Only the wake word will be detected
- `Commands Only`: Only voice commands will be detected
- `Nominal`: When the wake word is detected, the user can say a command

This software is [event](#events) based using a callback pattern. It can be implemented in a bare metal environment or with an operating system (FreeRTOS for instance).

## Example

```
// Platform dependent
extern void * g_audio_client;
extern audio_init();
extern audio_copy_samples_f32(void * audio_client, float32_t dst, uint32_t len);
 
snips_voice_t g_voice_command = { 0 };
snips_voice_output_t g_out = { 0 };

static void snips_voice_callback(snips_voice_event_t event, snips_voice_output_t * pOutput) {
       // Process the event. pOutput is not null if it is a detection event.
}

void app_standalone_run() {
	audio_init();
 
	// Snips options
	snips_voice_options_t options;
	snips_voice_get_default_options(&options);
 
	// Initialization
	snips_voice_init(&g_voice_command, &options, snips_voice_callback);

	// Start the voice library with mode nominal (wakeword + voice command)
	snips_voice_start_with_mode(&g_voice_command, SNP_VOICE_NOMINAL);

	while (1) {
		snips_audio_buffer_t * audio_buffer = snips_voice_next_audio_buffer(&g_voice_command);
  		// Copy available audio data in the library's buffer
		if (audio_copy_samples_f32(&g_audio_client, audio_buffer -> pData, audio_buffer -> len)) {
			g_out.class_index = 0;
			g_out.confidence = 0.0;
			snips_voice_run(&g_voice_command, &g_out);
		}
	}
}
``` 

## Audio Format

- 16 bit signed little endian
- 16kHz
- mono channel

## Events

The `snips_voice_callback` is called on these events:

- `SNIPS_VOICE_START_WAKEWORD`: Wakeword recognition starts. You can start audio capture and feed the library
- `SNIPS_VOICE_WAKEWORD_FOUND`: Wakeword found. The confidence can be accessed in the given `snips_voice_output_t`.
- `SNIPS_VOICE_START_VOICE_COMMAND`: Voice command recognition starts. You can start audio capture and feed the library
- `SNIPS_VOICE_COMMAND_FOUND`: Voice command found. The index of command and its confidence can be accessed in the given `snips_voice_output_t`.
- `SNIPS_VOICE_COMMAND_NOT_FOUND`: No voice command was found during the listening. This event can occurs when the library timeout (can be set in the library options).
- `SNIPS_VOICE_START_PROCESSING`: The library starts its processing. You can use this event to start benching the library.
- `SNIPS_VOICE_END_PROCESSING`: The library ends its processing. You can use this event to end the benchmark.

## API

### Snips cortex voice

```c
typedef struct snips_cortex_voice_t {
	uint32_t memory[20000]; /* Memory needed to run the library */
} snips_cortex_voice_t;
```

### Definitions

```c
/*! @brief Snips cortex voice kind */
typedef enum snp_cortex_voice_kind_t {
	SNIPS_CORTEX_VOICE_WAKEWORD = 1,
	SNIPS_CORTEX_VOICE_COMMAND,
	SNIPS_CORTEX_VOICE_NUM_KIND,
} snp_cortex_voice_kind_t;
```

```c
/*! @brief Snips cortex voice event */
typedef enum snips_cortex_voice_event_t {
	SNIPS_CORTEX_VOICE_START_WAKEWORD = 1,
	SNIPS_CORTEX_VOICE_START_VOICE_COMMAND,
	SNIPS_CORTEX_VOICE_COMMAND_FOUND,
	SNIPS_CORTEX_VOICE_COMMAND_NOT_FOUND,
	SNIPS_CORTEX_VOICE_WAKEWORD_FOUND,
	SNIPS_CORTEX_VOICE_START_PROCESSING,
	SNIPS_CORTEX_VOICE_END_PROCESSING,
	SNIPS_CORTEX_VOICE_NUM_EVENT,
} snips_cortex_voice_event_t;
```
```c
/*! @brief Snips cortex voice mode */
typedef enum snips_cortex_voice_mode_t {
	SNIPS_CORTEX_VOICE_NOMINAL = 1,  /* When a Wakeword is detected, listen for a voice command */
	SNIPS_CORTEX_VOICE_HOTWORD_ONLY, /* Only detect the wakeword */
	SNIPS_CORTEX_VOICE_COMMAND_ONLY, /* Only detect voice commands. When the timeout is reached, command not found is sent */
    SNIPS_CORTEX_VOICE_COMMAND_ONLY_CONTINUOUS, /*!< Only detect voice commands. No timeout is applied in the detection  */
	SNIPS_CORTEX_VOICE_NUM_MODE,
} snips_cortex_voice_mode_t;
```

```c
/*! @brief Snips cortex voice output, it represents a decision made by the library */
typedef struct snips_cortex_voice_output_t {
	uint32_t class_index;         /* Index of the class detected */
	float confidence;             /* Confidence of the decision */
	snp_cortex_voice_kind_t kind; /* Kind: Wakeword or Voice Command */
} snips_cortex_voice_output_t;
```
```c
/*! @brief Snips cortex audio buffer */
typedef struct snips_cortex_audio_buffer_t {
	uint16_t len; /* Length of the buffer requested by the library */
	float *pData; /* Pointer to the buffer where the library is expected to found the data of the buffer */
} snips_cortex_audio_buffer_t;
```
```c
typedef void (*snips_cortex_voice_callback_event)(snips_cortex_voice_event_t event, snips_cortex_voice_output_t * pOutput);
```

```c
/*! @brief Snips cortex voice options */
typedef struct snips_cortex_voice_options_t {
	uint32_t cmd_max_duration_ms;  /* Max duration for voice command detection */
	float cmd_threshold;           /* Threshold for voice command between 0.0 and 1.0 */
	float ww_threshold;          /* Threshold for Wakeword between 0.0 and 1.0 */
} snips_cortex_voice_options_t;
```

### Methods
```c
/**
 * @brief  Get default snips voice cortex options.
 * @param[in,out] opt          points to an instance of snips_voice_cortex_option_t.
 */
void snips_cortex_voice_get_default_options(snips_cortex_voice_options_t *opt);
```

```c
/**
 * @brief  Initialize snips cortex voice.
 * @param[in,out] ptr          points to an instance of snips_cortex_voice_t.
 * @param[in] options          options to use for the voice recognition.
 * @param[in] callback_event   callback to forward event and decison made by the voice recognition
 */

void snips_cortex_voice_init(snips_cortex_voice_t *ptr, snips_cortex_voice_options_t * options, snips_cortex_voice_callback_event callback_event);
```

```c
/**
 * @brief  Start voice recognition with a specific mode. This needs to be called in order to launch the recognition.
 * @param[in,out] ptr       points to an instance of snips_cortex_voice_t.
 * @param[in] mode          mode to use for voice recognition.
 */
void snips_cortex_voice_start_with_mode(snips_cortex_voice_t *ptr, snips_cortex_voice_mode_t mode);
```

```c
/**
 * @brief  Get next audio buffer to be filled for the next time the library runs.
 * @param[in,out] ptr       points to an instance of snips_cortex_voice_t.
 * @return a pointer to a buffer audio to be filled
 */
snips_cortex_audio_buffer_t * snips_cortex_voice_next_audio_buffer(snips_cortex_voice_t *ptr);
```

```c
/**
 * @brief  Run the voice recognition on the last audio buffer filled (call first the method above and then run the analysis).
 * @param[in,out] ptr       points to an instance of snips_cortex_voice_t.
 * @param[in,out] pOutput   points to the output of the recogniton, this decision will be forward to the callback provided during intialization with the corresponding event
 */
void snips_cortex_voice_run(snips_cortex_voice_t *ptr, snips_cortex_voice_output_t * pOutput);
```