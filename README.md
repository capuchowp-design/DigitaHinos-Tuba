# DigitaHinos Tuba

Visualizador MIDI com tuba em Si♭ animada (4 pistões, tabela de digitação completa de Si0 a Si♭4, com as digitações alternativas em pistões pequenos): as válvulas descem sobre o corpo da tuba (e a tubulação extra de cada válvula acende), com o harmônico, a pauta em clave de Fá e o compositor.

- Compositor com exportação WAV, MIDI, JSON e partitura em PDF (clave de Fá, com as válvulas sob cada nota); projetos salvos no navegador, autosave e importação de MIDI.
- Publicação: suba os arquivos no GitHub Pages. A cada versão nova, mude `CACHE_NAME` em `sw.js`.
- Válvulas: 1 = −2 semitons, 2 = −1, 3 = −3, 4 = −5. Alcance: Dó1 a Fá4 (notas fora dele são dobradas de oitava).
- Partitura (PDF e partitura dinâmica da tela inicial): desenho dos pistões sob cada nota (verde = apertado) com o número da combinação; segue a versão escolhida da tuba (3 ou 4 pistões).
- Repetições: as casas são lidas pelo número impresso ("1.2.", "3."); a repetição volta até completar todas as passagens (ex.: casas 1.2. + 3. = 3 passagens e a 3ª casa segue para o coro).

## Modo leve, offline e Pro
- **Modo leve ⚡**: liga sozinho em celular fraco (memória ≤ 2 GB ou ≤ 4 núcleos), pelo botão ⚡ no topo ou com `?lite=1` no endereço (`?lite=0` desliga naquela visita). Desliga animações/sombras/backdrop-filter, limita a resolução do desenho (DPR ≤ 1,5), tira o reverb, anima a ~30 quadros/s e usa buffer de áudio maior para o som não picotar.
- **Áudios offline**: botão "⬇ Baixar áudios para usar offline" (topo e tela inicial) pré-baixa os 9 samples da tuba (~1,9 MiB) para o Cache Storage, com progresso; ficam num cache separado que não é apagado quando o app atualiza. Hino já aberto também fica guardado para tocar offline.
- **Partitura e Pro**: no modo grátis, a partitura do hino mostra só o 1º sistema nítido e o restante desfocado com cadeado (🔒); com o Pro ativo, a partitura inteira fica nítida e o PDF é liberado.
