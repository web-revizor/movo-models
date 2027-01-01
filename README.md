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

## Parakeet Ultra

Speech recognition for 25 European languages, int8 ONNX for [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (`nemo_transducer`).
Release `parakeet-ultra-402e119`.

| who | what |
|---|---|
| NVIDIA | the base model, [parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| Moondream | further training, [parakeet-ultra](https://huggingface.co/moondream/parakeet-ultra) |
| the sherpa-onnx project (csukuangfj) | export to ONNX and compression, [sherpa-onnx-nemo-parakeet-tdt-0.6b-ultra-int8](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-ultra-int8) |

**Changes to the original model**, made by the sherpa-onnx project: exported to ONNX, weights quantized to int8. The files here are theirs, revision `402e1190ce85b9793118ee223db21fb0d12f52db`, byte for byte: we changed nothing.

| file | bytes | SHA-256 |
|---|---|---|
| encoder.int8.onnx | 652282345 | `b43072e1b721f18a3df03fcfeb763ff7c4debdf29843598a3aba2f703e2780a3` |
| decoder.int8.onnx | 11845274 | `1fab98fe6c12aded87d2da66272cc9e148d0a0044ce3850a12fe56302ec4a922` |
| joiner.int8.onnx | 6355277 | `8a71aaccfdba3d451775507a889afd2257d2e754463fd81095a8c8f290f924c2` |
| tokens.txt | 93939 | `d58544679ea4bc6ac563d1f545eb7d474bd6cfa467f0a6e2c1dc1c7d37e3c35d` |

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), full text in [LICENSE](LICENSE). The model comes as is, without warranties. None of its authors is connected with Movo or endorses it.

## TinyASR

Speech recognition models of [tinyasr](https://github.com/dkaraush/tinyasr) by dkaraush, one file for a language or a group of languages. Unchanged copies of the author's files, revision [`82df8aa`](https://github.com/dkaraush/tinyasr/tree/82df8aaa266baacd80f54f80459028dd24e55b31/models). The English, Russian and Ukrainian model is not here: it comes with Movo.
Release `tinyasr-82df8aa`.

License: [Apache-2.0](https://github.com/dkaraush/tinyasr/blob/82df8aaa266baacd80f54f80459028dd24e55b31/LICENSE), full text beside the files of the release. The models come as they are, without warranties. Their author is not connected with Movo and does not endorse it.

| file | languages | bytes | SHA-256 |
|---|---|---|---|
| am.tzf.gz | Amharic | 36730123 | `51a75b6df8bdc1b1d220015c5a9849499dfe63b8e1c59b7e9d4fa5777f6bb827` |
| ar.tzf.gz | Arabic, Arabic (Egypt), Arabic (Levantine), Arabic (Gulf), Arabic (Iraq), Arabic (Morocco), Arabic (Algeria), Arabic (Tunisia), Arabic (Libya), Arabic (Sudan), Arabic (Yemen), Arabic (Mauritania) | 31288207 | `5fe1ead077de58c3ad899b9ca8f25bf64797872ca8f8a380d41a8ed927e8cbb4` |
| be.tzf.gz | Belarusian | 36771925 | `550c75a2e67f7d9a8f9a294a30d174ea3d4e6823035ce7905581f034c406f744` |
| bg-sr-hr-bs-sl-mk.tzf.gz | Bulgarian, Serbian, Serbian (Latin), Croatian, Bosnian, Slovenian, Macedonian | 36792926 | `633afa5ce0d5f8395bf340c40d74135e8c688e9039d7a29b2f3793ceb1fe55a9` |
| bn.tzf.gz | Bengali | 35834382 | `acf676cdf33b97072f83224a5af7af105f1a4d86d7e448b6a4afc5d387cba791` |
| el.tzf.gz | Greek | 35845004 | `d3f8672c1908d2bcc34c92ee33b32ea89deea0c0e94559b923d5b4a7f3cc2361` |
| en-es-it-pt.tzf.gz | English, Spanish, Italian, Portuguese | 32201841 | `7f2dcfcf16abd076769291aff538afa48ae08697c1ec69b90c7b9896f28b2e20` |
| en-fa.tzf.gz | English, Persian | 30111631 | `026ec5da9f9eede7619f2c18e1fe2766a389dd6368f998572d2edc7cb9e36411` |
| en-km.tzf.gz | English, Khmer | 30127841 | `3c967ecf85208ef859f8610084df306b844f01a82f072aeda1413f960774d590` |
| fa.tzf.gz | Persian | 35815700 | `aaec798b1752cac92070a21f76ade1eb5773d118990345006f92891978a81514` |
| fr-de.tzf.gz | French, German | 32274593 | `bad824503ae2250abab9004e36e863746e540209e01200a2294314e185a6b226` |
| gu-bn-pa-si-or-as.tzf.gz | Gujarati, Bengali, Punjabi, Sinhala, Odia, Assamese | 38290793 | `5199fb8981ed019731d7baa1b078043607814b9c10ee76f0ef741a4583d9c83d` |
| he.tzf.gz | Hebrew | 37799563 | `dcda824d137c690816796803af6dfccaab82beb3a1d9387e446803b12aa2d365` |
| hi-mr-ur.tzf.gz | Hindi, Marathi, Urdu | 31845599 | `5f537351717b1770462a9d5b5c073e02a8f861b7610afcf517f7b7127cff3840` |
| hu-fi-et.tzf.gz | Hungarian, Finnish, Estonian | 37774766 | `1a9748a89206e1dd0d34111d36e9c26e6ce81118da9258287601adcaaebca353` |
| id-ms.tzf.gz | Indonesian, Malay | 31307751 | `6182c427226c7ac59e92690fb86cde8414eba8ecb41af1d048bfb19d0e552756` |
| ja.tzf.gz | Japanese | 38764152 | `a45ae9ceefd835f445129186d305162ee40a2c7603b2c8bd762e4a51cbb303d7` |
| ka-hy.tzf.gz | Georgian, Armenian | 36813389 | `28977ea8f4dae34968e1bc8f717dc8c34773fdbad97e5991c4fa369e22e5d73b` |
| kk-ky.tzf.gz | Kazakh, Kyrgyz | 37766871 | `8cebf29c2f128fbbeed46a93681f47303dc80d0418a723671ba56fe2c2da1f06` |
| ko.tzf.gz | Korean | 37771646 | `90628502ceb88b0d06f7d47a0d01f2a2c5be7ff5df940050c8a58837396a24f0` |
| ku.tzf.gz | Kurdish (Kurmanji), Kurdish (Sorani) | 36787172 | `9036cad19914bbdef6e57e75632c397bfea8a38fa2c247ac07098deb73e4b04a` |
| lt-lv.tzf.gz | Lithuanian, Latvian | 36807639 | `908d833e27a77289c20ff114b9567e45836d33eb7b79af037df649906b7d6991` |
| mn.tzf.gz | Mongolian | 36715471 | `4ad0c074a4996f2e7de27a96504b5967fb53dc218b1c701c7c7b34d87f50f295` |
| my.tzf.gz | Burmese | 35838550 | `d0deec7b8c745e5f66424c3b98e745d300b0c5f881372a040216dfcbdffda7ce` |
| nl-sv-no-da-is-af.tzf.gz | Dutch, Swedish, Norwegian Bokmål, Norwegian Nynorsk, Danish, Icelandic, Afrikaans | 38278216 | `f3953e13b986071c11fc333ae6d9ca973fc0a67e9364fb5203e4ac7082e8d234` |
| pl-cs-sk.tzf.gz | Polish, Czech, Slovak | 31813790 | `571550b959e5214de3d8426db75cf108eda63bb532795200c32f0838fbb91849` |
| ro-sq.tzf.gz | Romanian, Albanian | 36809390 | `3ded1e7a2330cf38ebabbf1521d90f91ab6f3c32fbf01be009910fc190546d91` |
| ta-te-kn-ml.tzf.gz | Tamil, Telugu, Kannada, Malayalam | 38749394 | `650a602c38c3472f0edc7aed79419fa059dc1b8887dc2e49e2333503add04853` |
| tg.tzf.gz | Tajik | 36742404 | `33eaf337b15c98673606e8865be06aa5847c329aed16fd623ac80cdf46592785` |
| th-lo.tzf.gz | Thai, Lao | 36804890 | `eb8454822468b5d6b84846cd51ad92b1714278d435cefb818f8b43de68916e5c` |
| tk.tzf.gz | Turkmen | 36778359 | `17c8a03f92f6a80f3d20536fea81b685b8fe801f7b2226c767cf0f27fb27c967` |
| tr-az.tzf.gz | Turkish, Azerbaijani | 31313514 | `84120b4649fa4d0d44888ef149d03cac9e4cdfd895d3dd17739f07cc63c85f67` |
| tt-ba.tzf.gz | Tatar, Bashkir | 37754690 | `ef115fb5378a2dfed47504c39383fb64a57561fdc417044e1732a2959b7feb7c` |
| uz.tzf.gz | English, Uzbek (Latin), Uzbek (Cyrillic) | 34192850 | `525696fb30a35ca5adb5615faec55553f451b9c2aa5401b33fa15bec2ae833b6` |
| vi.tzf.gz | Vietnamese | 36794081 | `3181dd5e2382c447fb09e204b90dd43f5cf93d44dab32ee20bb2b162cee139bb` |
| yue.tzf.gz | Cantonese | 39728127 | `8e7cce5aed5c546930259bb7f0eb5073b72194c2a403775b5b30e00c32fec29e` |
| zh.tzf.gz | Simplified Chinese, Traditional Chinese | 37248441 | `5c381dab6ed388ac485c957835e3fe0d67edaebf00c98163b0666dabab478eea` |
