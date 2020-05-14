Per utilizzare il pacchetto PyAudio bisogna installare portaudio con il seguente comando:
```
sudo apt install portaudio19-dev
```
Crea un file testo chiamato requirements.txt con:
```
deepspeech
pyaudio
numpy
```
Installa i requisiti:
```
pip install -r requirements.txt
```
Crea un file Python trascrittore.py con:
```
import deepspeech
import numpy as np
import pyaudio
import time

#parametri pyaudio
format = pyaudio.paInt16
channels = 1
rate = 16000
chunk_size = 1024

#parametri per deepspeech
model_file = 'output_graph.pbmm'
lm_file = 'lm.binary'
trie_file = 'trie'
beam_width = 500
lm_alpha = 0.75
lm_beta = 1.85

#crea modello
model = deepspeech.Model(model_file, beam_width)
model.enableDecoderWithLM(lm_file, trie_file, lm_alpha, lm_beta)

#crea sessione
sess = model.createStream()

#elabora audio
text_processed = ''
def process_audio(in_data, frame_count, time_info, status):
    global text_processed
    data16 = np.frombuffer(in_data, dtype=np.int16)
    model.feedAudioContent(sess, data16)
    text = model.intermediateDecode(sess)
    if text != text_processed:
        print('Testo intermedio = {}'.format(text))
        text_processed = text
    return (in_data, pyaudio.paContinue)

# l'audio viene passato a deepspeech tramite callback
audio = pyaudio.PyAudio()
stream = audio.open(
    format=format,
    channels=channels,
    rate=rate,
    input=True,
    frames_per_buffer=chunk_size,
    stream_callback=process_audio
)

print('Comincia a parlare, quando hai finito premi Ctrl-C ...')
stream.start_stream()

try: 
    while stream.is_active():
        time.sleep(0.1)
except KeyboardInterrupt:
    stream.stop_stream()
    stream.close()
    audio.terminate()
    print('Finished recording.')
    #ottieni testo
    text = model.finishStream(sess)
    print('Testo finale = {}'.format(text))
```
