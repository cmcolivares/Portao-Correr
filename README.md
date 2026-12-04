# Portão corrediço de 2 folhas – PAP com PLC Modicon TM221

Maquete de um portão de correr com **duas folhas** que se afastam do centro, acionadas por **cremalheira e pinhão** e comandadas por um autómato **Schneider Electric Modicon TM221**, programado no **EcoStruxure Machine Expert Basic v1.3**. O projeto inclui também um **simulador 3D interativo**.

Projeto de Aptidão Profissional (PAP) · Orientação: Prof. Eng. C. Olivares

![Maquete em 3D](img/render_geral.jpg)

## Funcionalidades

- Botões **ABRIR**, **FECHAR** e **STOP**, e botão de **emergência** encravável com corte por hardware
- **Fotocélula anti-entalamento**: se o feixe for cortado durante o fecho, o portão reabre
- **Fecho automático** temporizado (3 a 58 s, regulável por potenciómetro)
- **Lâmpada intermitente** no pilar, com pré-aviso e cadência regulável
- **Velocidade dos motores** regulável (regulador PWM ou `%PWM0` do autómato)
- **Vigilância de manobra**: falha se um fim de curso não for atingido em 15 s
- Cada folha tem o seu motor e para no seu próprio fim de curso

## Características da maquete

| Característica | Valor |
|---|---|
| Folhas | 2 × 270 × 160 mm (540 mm fechadas) |
| Passagem livre | 440 mm |
| Curso de cada folha | 230 mm |
| Acionamento | cremalheira módulo 1 + pinhão Z20 |
| Motores | 2 × motorredutor JGB37-520, 24 V DC, 60 rpm |
| Tempo de manobra | 6 a 8 s |
| Autómato | TM221CE16R (relés) ou TM221CE16T (transístor) |
| Base | MDF 1100 × 300 mm |

## Estrutura do repositório

```
├── docs/        Sebenta técnica (Word e PDF)
├── plc/         Programa do Machine Expert Basic (.smbp)
├── stl/         Peças para impressão 3D
├── simulador/   Simulador 3D (index.html)
└── img/         Imagens do projeto
```

## Entradas e saídas do TM221

| Endereço | Símbolo | Descrição |
|---|---|---|
| %I0.0 | BP_ABRIR | Botão abrir (NA) |
| %I0.1 | BP_FECHAR | Botão fechar (NA) |
| %I0.2 | BP_STOP | Stop / rearme (NF) |
| %I0.3 | EMERG_OK | Emergência (NF) |
| %I0.4 | FOTO_LIVRE | Fotocélula, 1 = feixe livre |
| %I0.5 – %I0.8 | FC_… | Fins de curso aberto/fechado de cada folha (NF) |
| %IW0.0 / %IW0.1 | POT_… | Potenciómetros da cadência do pisca e do fecho automático |
| %Q0.0 | MOT_EN | Potência dos motores / `%PWM0` |
| %Q0.1 – %Q0.4 | KA1 – KA4 | Abrir/fechar folha esquerda e direita |
| %Q0.5 | PISCA | Lâmpada âmbar no pilar |
| %Q0.6 | H_FALHA | Sinal de falha / emergência |

## Como usar

**Programa**
1. Abrir `plc/` no EcoStruxure Machine Expert Basic v1.3.
2. Testar primeiro no simulador do próprio software.
3. Ligar o TM221 por USB mini-B, transferir o programa e pôr em RUN.

**Peças 3D**
1. Imprimir os ficheiros de `stl/` (PLA; o pinhão em PETG).
2. Imprimir primeiro um pinhão e uma cremalheira e testar o engrenamento.
3. Os ficheiros podem ser importados no Tinkercad para alterar.

**Simulador 3D**
- Abrir `simulador/index.html` num browser com ligação à internet (usa three.js por CDN).
- Ou ativar o **GitHub Pages** neste repositório e abrir `https://<utilizador>.github.io/<repositorio>/simulador/`.
- Arrastar para rodar a vista, roda do rato para aproximar. Teclas: A abrir · F fechar · S stop · E emergência · B feixe · C carro.

## Segurança

- A ligação a 230 V do TM221CE16R é feita no quadro da bancada e verificada pelo professor.
- A emergência corta a alimentação dos motores por hardware, independentemente do autómato.
- STOP, emergência, fotocélula e fins de curso usam contactos NF: um fio solto faz parar o portão.

## Documentação

A sebenta completa, em `docs/`, inclui a lista de material e onde comprar, os cálculos justificativos dos motores, os desenhos das peças, o método de construção, os esquemas elétricos, o GRAFCET, o programa e a lista de ensaios.

---

Prof. Eng. C. Olivares – PAP – Portão corrediço de 2 folhas – 3D em PLC
