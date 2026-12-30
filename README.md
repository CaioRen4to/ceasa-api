# ceasa-api

Backend da Ceasa (Ardith): régua de cobrança para boxes.

**Status:** ainda não iniciado. Este repositório reserva o lugar do backend.

O frontend de demonstração, com dados fictícios, está em [ceasa-web](https://github.com/CaioRen4to/ceasa-web). Ele guarda tudo no navegador. Ligar este backend é o que permite login real, papéis no servidor e dados fora do navegador.

## O que o backend precisa cobrir

- Login e perfis (administrador e usuário) validados no servidor.
- Isolamento dos dados de cada cliente.
- Importação de planilha sem duplicar (código único da dívida).
- Régua de cobrança e envio pelo WhatsApp oficial, com confirmação humana.
- Registro de auditoria que não se apaga e respeito à LGPD.

Nenhum dado real de cliente vai neste repositório.
