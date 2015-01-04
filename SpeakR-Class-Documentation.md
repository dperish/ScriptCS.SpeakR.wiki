# ScriptPack.SpeakR

A script pack for ScriptCS that exposes the text-to-speech methods from the System.Speech library.  

Unless otherwise noted, all methods in the SpeakR class return a reference to the class so that the calls can be chained in a fluent way.

---
##### SpeakR.Speak(System.String prompt)
Synchronously speaks the contents of a string.

|Name | Description |
|-----|------|
|prompt: |The text to speak.|

---
##### SpeakR.SpeakWrite(System.String prompt)
Synchronously speaks and writes out the string contents to the console.

|Name | Description |
|-----|------|
|prompt: |The text to speak.|

---
##### SpeakR.SetOutputToWaveFile(System.String path)
Configures the SpeechSynthesizer object to append output to a file that contains Waveform format audio.

|Name | Description |
|-----|------|
|path: |The path to the file.|

---
##### SpeakR.GetInstalledVoices
Returns all of the installed speech synthesis (text-to-speech) voices.

Returns: Returns a read-only collection of the voices currently installed on the system.

---
##### SpeakR.SelectVoice(System.String name)
Selects a specific voice by name.

|Name | Description |
|-----|------|
|name: |The name of the voice to select.|

---
##### SpeakR.SelectVoiceByHints(System.Speech.Synthesis.VoiceGender,System.Speech.Synthesis.VoiceAge,System.Int32,System.Globalization.CultureInfo)

Selects a voice with specific characteristics.

---
##### SpeakR.Rate(System.Int32 rate)

Sets the speaking rate of the SpeechSynthesizer object.

|Name | Description |
|-----|------|
|rate: |The speaking rate of the SpeechSynthesizer object, from -10 through 10.|


---
##### SpeakR.Volume(System.Int32 volume)

 Sets the output volume of the SpeechSynthesizer object.

|Name | Description |
|-----|------|
|volume: |The volume of the SpeechSynthesizer, from 0 through 100.|


---
##### SpeakR.Gender(System.Speech.Synthesis.VoiceGender gender)

 Sets the gender of the SpeechSynthesizer object with a VoiceGender enumeration.



---
##### SpeakR.Gender(System.String gender)

 Sets the gender of the SpeechSynthesizer object by parsing a string into a VoiceGender enumeration.



---
##### SpeakR.Age(System.Speech.Synthesis.VoiceAge age)

 Sets the age of the SpeechSynthesizer object with a VoiceAge enumeration.



---
##### SpeakR.Age(System.String age)

 Sets the age of the SpeechSynthesizer object by parsing a string into a VoiceAge enumeration.



---
##### SpeakR.VoiceAlternate(System.Int32 alternate)

 Sets the position of the voice to select from the installed voices.



---
##### SpeakR.Culture(System.Globalization.CultureInfo culture)

 Sets the culture of the SpeechSynthesizer object to a System.Globalization.CultureInfo selection.



---
##### SpeakR.Culture(System.String ieftLanguageTag)

 Sets the culture of the SpeechSynthesizer object by parsing a string into a CultureInfo object.

|Name | Description |
|-----|------|
|ietfLanguageTag: |The name of a language as specified by the RFC 4646 standard.|


---