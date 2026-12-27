# Flyers do Cinturão Digital FlySeg (A6, frente e verso)

- `Flyer2-Vizinhanca-Segura-A6.pdf`: Programa Vizinhança Segura. QR `cinturao.digital/flyer2`.
- `Flyer3-Presenca-A6.pdf`: Presença (reconhecimento facial na entrada). QR `cinturao.digital/flyer3`, que leva a cinturao.digital/presenca.
- Arquivos para a gráfica: 105 × 148 mm, 2 páginas cada (frente e verso), sem sangria. Contato: WhatsApp (11) 4283-7330.
- `fonte/`: os lados como estão no canvas do Claude Design, as imagens e o gerador do PDF. Rode de dentro de `fonte/`: `python3 dc2pdf.py saida.pdf mapa.json flyer2-frente.dc.html flyer2-verso.dc.html`.
- Versão 10 × 14 cm (gráfica, medida final já cortada): `*-10x14.pdf` (100 × 140 mm). Mesmo desenho do A6, reduzido por igual; gerador `fonte/dc2pdf_10x14.py` (rode de dentro de `fonte/`: `python3 dc2pdf_10x14.py saida.pdf 0 mapa.json flyer2-frente.dc.html flyer2-verso.dc.html`).
- Fundo escuro até a borda: para a gráfica use `*-10x14-sangria-3mm.pdf` (106 × 146 mm, 3 mm de fundo a mais em cada lado, cortado em 10 × 14). Gerado com sangria 3 no mesmo comando. Peça conversão para CMYK e uma prova antes da tiragem.
