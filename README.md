# Clube do Xadrez

Projeto de extensão ECA do IFSP Campus Hortolândia. O site está em [index.html](index.html). Mantenha a publicação na raiz e use caminhos relativos para os recursos.

- [Edição 2026/2](edicoes/2026-2/README.md)
- [Histórico de alterações](CHANGELOG.md)
- [Instruções para a próxima equipe](CONTRIBUTING.md)

Destino previsto em `extensao-eca/clube-de-xadrez`. A publicação e a reutilização dependem de autorização.

---

# ♟️ Registro Automático de Partidas de Xadrez com ESP32-CAM

Sistema embarcado e de visão computacional de baixo custo para digitalização de partidas de xadrez em formato PGN, desenvolvido como projeto de extensão  no curso de **Engenharia de Controle e Automação** do **IFSP — Câmpus Hortolândia**.

Este projeto substitui os 64 sensores magnéticos/RFID por **um único sensor óptico (ESP32-CAM + base MB)** acoplado a um braço articulado e processado em Python (`OpenCV` + `python-chess`).

> **Nota:** O script disponibilizado neste repositório corresponde à **versão base de demonstração (MVP)** desenvolvida para a extensão. Módulos avançados de filtragem de oclusão 3D, controle adaptativo de exposição/ganho e automação completa de torneios encontram-se em desenvolvimento para Trabalho de Conclusão de Curso (TCC).

---

##  Como Executar

1. Instale as dependências em Python 3.10+:
   ```bash
   pip install opencv-python numpy python-chess
   ```

## Origem acadêmica

Versão para divulgação da atividade de extensão de 2026/2, elaborada pela equipe discente com orientação docente do IFSP Câmpus Hortolândia. O acervo acadêmico preserva a autoria individual. Esta cópia tem histórico independente.
