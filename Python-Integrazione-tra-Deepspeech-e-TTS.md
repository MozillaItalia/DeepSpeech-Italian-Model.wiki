## Installazione TTS
Il modello Deepspeech può essere utilizzato con il modello TTS (Text to Speech) del progetto Mozilla Common Voice. 
 
Per semplicità in questo tutorial verrà utilizzato il modello "Tacotron 2 + Forward Attention + PWGAN" allenato in inglese (successivamente quando disponibile verrà usato quello in italiano) installato su un applicazione Flask.  

Andate su https://github.com/mozilla/TTS/wiki/Released-Models e seguite le istruzioni per installare il pacchetto Python.

Una volta installato il pacchetto, eseguite 
```
python -m TTS.server.server
```
ed aprite http://localhost:5002

## Utilizzo TTS
Con questo script potrete mandare il testo all'API e riceverete la risposta audio

```
import requests
import pyaudio  
import wave  

def play_wav(audio_filename):
    chunk = 1024 
    f = wave.open(audio_filename,"rb")  
    p = pyaudio.PyAudio()  
    stream = p.open(format = p.get_format_from_width(f.getsampwidth()),  
                    channels = f.getnchannels(),  
                    rate = f.getframerate(),  
                    output = True)  
    data = f.readframes(chunk)
    while len(data) > 0:  
        stream.write(data)  
        data = f.readframes(chunk)  
    stream.stop_stream()  
    stream.close()  
    p.terminate()  


audio_filename = 'response.wav'
input_text = "how are you doing?"
url = 'http://localhost:5002/api/tts?text={}'.format(input_text)
r = requests.get(url)
with open(audio_filename, 'wb') as f:
    f.write(r.content)
play_wav(audio_filename)
```

## Integrazione con Deepspeech
Con questo script potrete parlare ed il TTS cercherà di ripetere quello che dite
```
import deepspeech
import numpy as np
import pyaudio
import time
import requests
import wave  


def process_audio(in_data, frame_count, time_info, status):
    global text_processed
    data16 = np.frombuffer(in_data, dtype=np.int16)
    model.feedAudioContent(sess, data16)
    text = model.intermediateDecode(sess)
    if text != text_processed:
        print('Testo intermedio = {}'.format(text))
        text_processed = text
    return (in_data, pyaudio.paContinue)
    
def play_wav(audio_filename):
    chunk = 1024 
    f = wave.open(audio_filename,"rb")  
    p = pyaudio.PyAudio()  
    stream = p.open(format = p.get_format_from_width(f.getsampwidth()),  
                    channels = f.getnchannels(),  
                    rate = f.getframerate(),  
                    output = True)  
    data = f.readframes(chunk)
    while len(data) > 0:  
        stream.write(data)  
        data = f.readframes(chunk)  
    stream.stop_stream()  
    stream.close()  
    p.terminate()  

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

print('Comincia a parlare ed io ripeterò quello che dici, quando hai finito premi Ctrl-C ...')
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
    audio_filename = 'response.wav'
    url = 'http://localhost:5002/api/tts?text={}'.format(text)
    r = requests.get(url)
    with open(audio_filename, 'wb') as f:
        f.write(r.content)
    play_wav(audio_filename)
```