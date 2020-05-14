Importa il modulo deepspeech
```
import deepspeech
```
Crea il modello
```
model_file = 'output_graph.pbmm'
beam_width = 500
model = deepspeech.Model(model_file, beam_width)
```
Aggiungi il modello italiano
```
lm_file = 'lm.binary'
trie_file = 'trie'
lm_alpha = 0.75
lm_beta = 1.85
model.enableDecoderWithLM(lm_file, trie_file, lm_alpha, lm_beta)
```
Ci sono due metodi per trascrivere il file audio: Batch e Streaming
## Batch
Importa il file audio
```
import wave
audio_file = 'test.wav'
w = wave.open(audio_file , 'r')
rate = w.getframerate()
frames = w.getnframes()
buffer = w.readframes(frames)
```
Verificare che la frequenza di campionamento del file audio sia 16KHz (uguale a quella del modello)
```
print(rate)
print(model.sampleRate())
```
Il tipo di dato di buffer è byte array ma il modello ha bisogno di 16-bit int array per cui dobbiamo convertire
```
import numpy as np
data16 = np.frombuffer(buffer, dtype=np.int16)
```
Ottieni il testo dal modello
```
text = model.stt(data16)
print(text)
```
## Streaming
Apri la sessione streaming
```
sess = model.createStream()
```
Passa ripetutamente blocchi di buffer vocali
```
buffer_len = len(buffer)
offset = 0
batch_size = 16384
text = ''
while offset < buffer_len:
    end_offset = offset + batch_size
    chunk = buffer[offset:end_offset]
    data16 = np.frombuffer(chunk, dtype=np.int16)
    model.feedAudioContent(sess, data16)
    text = model.intermediateDecode(sess)
    print(text)
    offset = end_offset
```
Chiudi la sessione ed ottieni il testo finale
```
text = model.finishStream(sess)
print(text)
```