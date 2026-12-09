# Speech recognition files for SpeakUp (Turkish)

These files are fetched by the SpeakUp app, once, to recognise the learner's speech on their own device.

## Model (encoder.int8.onnx, decoder.onnx, joiner.int8.onnx, tokens.txt)
"seda-v0.2-tiny", a Turkish streaming speech recognition model, distilled from seda-v0.2 by atasoglu
(https://huggingface.co/atasoglu/seda-v0.2). Unmodified files. Licence: Creative Commons Attribution-ShareAlike 4.0
(https://creativecommons.org/licenses/by-sa/4.0/). Its training sources and their licences are listed in the model's card.

## Engine (sherpa-onnx-wasm-web.js, sherpa-onnx-wasm-web.wasm, sherpa-onnx-asr.js)
sherpa-onnx v2.0.4 (k2-fsa), Apache-2.0, built to WebAssembly with one patch (speakup-lm.patch, which adds language-model
fields to the configuration). It contains ONNX Runtime 1.28.2 (MIT, Microsoft), the Emscripten runtime (MIT/UIUC) and
statically linked kaldi-native-fbank, kaldifst/OpenFst and kaldi-decoder (Apache-2.0).
