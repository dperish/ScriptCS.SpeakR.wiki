# ScriptPack.SpeakR
---
##### SpeakR.Speak(System.String)
Synchronously speaks the contents of a string.

|Name | Description |
|-----|------|
|prompt: |The text to speak.|

---
##### SpeakR.SpeakWrite(System.String)
Synchronously speaks and writes out the string contents to the console.

|Name | Description |
|-----|------|
|prompt: |The text to speak.|

---
##### SpeakR.SetOutputToWaveFile(System.String)
Configures the SpeechSynthesizer object to append output to a file that contains Waveform format audio.

|Name | Description |
|-----|------|
|path: |The path to the file.|

---
##### SpeakR.GetInstalledVoices
Returns all of the installed speech synthesis (text-to-speech) voices.

Returns: Returns a read-only collection of the voices currently installed on the system.

---
##### SpeakR.SelectVoice(System.String)
Selects a specific voice by name.

|Name | Description |
|-----|------|
|name: |The name of the voice to select.|

---
##### SpeakR.SelectVoiceByHints(System.Speech.Synthesis.VoiceGender,System.Speech.Synthesis.VoiceAge,System.Int32,System.Globalization.CultureInfo)

Selects a voice with specific characteristics.

---
##### SpeakR.Rate(System.Int32)

Sets the speaking rate of the SpeechSynthesizer object.

|Name | Description |
|-----|------|
|rate: |The speaking rate of the SpeechSynthesizer object, from -10 through 10.|


---
##### SpeakR.Volume(System.Int32)

 Sets the output volume of the SpeechSynthesizer object.

|Name | Description |
|-----|------|
|volume: |The volume of the SpeechSynthesizer, from 0 through 100.|


---
##### SpeakR.Gender(System.Speech.Synthesis.VoiceGender)

 Sets the gender of the SpeechSynthesizer object with a VoiceGender enumeration.



---
##### SpeakR.Gender(System.String)

 Sets the gender of the SpeechSynthesizer object by parsing a string into a VoiceGender enumeration.



---
##### SpeakR.Age(System.Speech.Synthesis.VoiceAge)

 Sets the age of the SpeechSynthesizer object with a VoiceAge enumeration.



---
##### SpeakR.Age(System.String)

 Sets the age of the SpeechSynthesizer object by parsing a string into a VoiceAge enumeration.



---
##### SpeakR.VoiceAlternate(System.Int32)

 Sets the position of the voice to select from the installed voices.



---
##### SpeakR.Culture(System.Globalization.CultureInfo)

 Sets the culture of the SpeechSynthesizer object to a System.Globalization.CultureInfo selection.



---
##### SpeakR.Culture(System.String)

 Sets the culture of the SpeechSynthesizer object by parsing a string into a CultureInfo object.

|Name | Description |
|-----|------|
|ietfLanguageTag: |The name of a language as specified by the RFC 4646 standard.|


---