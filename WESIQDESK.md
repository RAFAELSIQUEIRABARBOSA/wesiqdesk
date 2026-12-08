# WESIQDesk

Acesso remoto do suporte WESIQ. É o [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.4 com a marca WESIQ
(nome, ícone, logo e cores) e o servidor WESIQ embutido (200.150.201.88, chave pública FJfUu0y0ojolvTK1HcPxQ1FiPMDJn+7Hriq7Mn6j4HA=).

- Branch `wesiqdesk`: código do RustDesk 1.5.4 + pasta `wesiq/` (ícones, logo, configuração) e o workflow
  `.github/workflows/wesiqdesk-windows.yml`, que aplica a marca e compila o Windows (.exe portátil e .msi).
- Os binários saem em Releases.
- Licença: AGPL-3.0, a mesma do RustDesk (arquivo LICENCE). Este repositório é público para cumprir a licença.
- Passos de marca adaptados de [rdgen](https://github.com/bryangerlach/rdgen) (GPL-3.0), arquivos em `wesiq/patches/`.

Download para clientes: https://wesiq.com.br/desk/