<div align="center">

<img src="https://raw.githubusercontent.com/web-revizor/movo/main/docs/logo.png" alt="Movo" width="96">

# Speech models for Movo

[**Download Movo**](https://github.com/web-revizor/movo/releases/latest) · [About the app](https://github.com/web-revizor/movo)

</div>

Copies of the speech models that [Movo](https://github.com/web-revizor/movo) can download, so that a download keeps
working when the original page changes. Each model is a [release](https://github.com/web-revizor/movo-models/releases)
with its files; Movo checks every file against the SHA-256 below.

## Parakeet UK

Ukrainian speech recognition, int8 ONNX for [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (`nemo_transducer`).
Release `parakeet-uk-8edc8db`.

| who | what |
|---|---|
| NVIDIA | the base model, [parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| Yurii Ihnatov (ihnatov-yuri) | training for Ukrainian, [parakeet-tdt-0.6b-v3-uk](https://huggingface.co/ihnatov-yuri/parakeet-tdt-0.6b-v3-uk) |
| byte24 | export to ONNX and compression, [parakeet-tdt-0.6b-v3-uk-int8-sherpa](https://huggingface.co/byte24/parakeet-tdt-0.6b-v3-uk-int8-sherpa) |

**Changes to the original model**, made by byte24: exported to ONNX; MatMul and pointwise Conv weights quantized to int8,
depthwise convolutions kept in fp32. The files here are byte24's, revision
`8edc8db756eda3cdb15093b86241d6eb6e1bf690`, byte for byte: we changed nothing.

| file | bytes | SHA-256 |
|---|---|---|
| encoder.int8.onnx | 652836023 | `e0ee98f1a7dcd862f8ad124a7483ebd3fb97ed26f7d7705ec8e37fcfae955128` |
| decoder.int8.onnx | 11845274 | `46427cd2a708c9982492b286464738980f124eff78003d88e24025b63229ab0d` |
| joiner.int8.onnx | 6355277 | `cbaf41a8d824cfa6c33d9db30a3765408b81fbc4b1e6a89967e5e9c1e203277e` |
| tokens.txt | 93939 | `d58544679ea4bc6ac563d1f545eb7d474bd6cfa467f0a6e2c1dc1c7d37e3c35d` |

License of all three: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE). The model
comes as is, without warranties. None of its authors is connected with Movo or endorses it.
