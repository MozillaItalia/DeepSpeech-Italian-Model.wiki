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