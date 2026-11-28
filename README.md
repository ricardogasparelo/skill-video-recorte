# video-recorte — você recortado comentando vídeos

> Skill do Claude Code que monta Reels/TikTok/Shorts (9:16) no estilo "comentário/análise": a pessoa aparece **recortada, sem fundo**, na parte de baixo da tela, falando para a câmera, com outros vídeos passando atrás dela e trechos em tela cheia intercalados.

**👤 Autor:** Ricardo Gasparelo · [Portfólio](https://githubiogithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/)

---

## O problema

Vídeos de comentário exigem escolher, entre várias tomadas, só aquelas em que a pessoa olha para a câmera, tirar tosse e palavras cortadas, recortar a pessoa, encaixar os vídeos de fundo e ainda legendar e animar. É um trabalho longo e fácil de errar.

## O que eu construí

Um fluxo local, em etapas, com conferência no final:

| # | Etapa | O que acontece |
|---|---|---|
| 1 | Roteiro | falas curtas por bloco, marcando onde entra cada trecho em tela cheia |
| 2 | Transcrição | palavra por palavra, sem juntar tomadas repetidas |
| 3 | Olhar | detecta os trechos em que a pessoa olha para o lado e usa só os que olham para a câmera |
| 4 | Blocos | apara cada faixa pela fala real (tira tosse e respiração) e recorta a pessoa |
| 5 | Final | legenda dinâmica minimalista, motions, dissolves, volume padronizado (−14 LUFS) e .srt |
| 6 | Conferência | folha de quadros e nova transcrição do vídeo final para ler a legenda inteira |

## Decisões de design

- **Só olhando para a câmera**, verificado por detecção de rosto em cada take novo.
- **Voltas suaves:** depois de um trecho em tela cheia a pessoa entra com fade, nunca com corte seco.
- **Margens do Reels respeitadas:** nada de texto nas áreas cobertas pela interface das redes.
- **Fatos conferidos:** nomes, cargos e números vêm do usuário ou de fonte citada e são listados para revisão.

## Tecnologias

`Claude Code (skills)` `Python` `FFmpeg` `faster-whisper` `detecção de rosto` `recorte de pessoa` `Remotion (React)` `TypeScript`

## Skills irmãs

- [skill-video-pessoa](https://github.com/ricardogasparelo/skill-video-pessoa)
- [skill-video-ia](https://github.com/ricardogasparelo/skill-video-ia)
- [skill-editor-video](https://github.com/ricardogasparelo/skill-editor-video)

---

### Sobre o código

Este repositório é a **vitrine** da skill. O código-fonte completo é privado. Para uma demonstração, fale comigo no [LinkedIn](https://www.linkedin.com/in/ricardo-gasparelo-212381380/).

© 2026 Ricardo Friedrich Gasparelo. Todos os direitos reservados. Veja [LICENSE](LICENSE).
