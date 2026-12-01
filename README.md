<h1 align="center">MapFiber</h1>

<p align="center">
  App de campo para provedores de internet: mapa da rede de fibra, viabilidade de endereço, portas das CTOs e montagem da rede direto no celular.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django%205.2-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet">
  <img src="https://img.shields.io/badge/PWA%20offline-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

> **Vitrine do projeto.** O código-fonte é privado, porque o MapFiber é um produto comercial.
> Os prints abaixo usam uma rede **fictícia**, criada só para demonstração.

---

<p align="center">
  <img src="docs/mapa-rede.png" width="270" alt="Mapa da rede com CTOs e cabos">
  &nbsp;
  <img src="docs/viabilidade.png" width="270" alt="Resultado de viabilidade de um endereço">
</p>

<p align="center">
  <img src="docs/indicadores.png" width="820" alt="Painel de indicadores do administrador">
</p>

## O problema

O técnico de um provedor precisa responder na rua, rápido: *"dá para instalar fibra neste endereço?"*.
A informação costuma estar espalhada em arquivos do Google Earth, planilhas e na cabeça de quem montou a rede.
O MapFiber junta tudo num app que abre no celular, funciona sem sinal e mostra a resposta em segundos.

## Funcionalidades

**App de campo (celular)**
- **Viabilidade**: toque no mapa, busque um endereço ou use o GPS. O app calcula a distância **pela rua** até a CTO mais próxima com porta livre e ignora as CTOs lotadas.
- **Portas das CTOs**: grade de portas (livre, ocupada, reservada, com defeito), com cliente, observação e histórico de quem mudou cada porta.
- **Montar a rede**: criar CTOs, caixas de emenda e cabos direto no mapa, com metragem na hora, cor da fibra (padrão ABNT), VLAN e saída do splitter.
- **Rastrear fibra** da CTO até a OLT e **diagrama de emenda** fibra a fibra.
- **Rompimento**: marca o ponto do corte e mostra na hora as CTOs e os clientes afetados.
- **Potência óptica** por porta, com alerta fora da faixa e gráfico do histórico.
- **Fotos da CTO** (antes, depois, geral).
- **Funciona sem sinal**: baixa os mapas, registra as alterações offline e sincroniza quando a internet volta, avisando se houver conflito.

**Painel do administrador**
- Importação de mapas **KML, KMZ, CSV, XLS e XLSX**, com as cores e ícones do Google Earth, e editor de mapas.
- **Indicadores**: clientes ligados, portas livres, ocupação da rede, CTOs críticas e crescimento em 12 meses.
- Usuários com perfis (administrador, técnico, consulta), relatórios em PDF/CSV, backups e configurações.
- **Integração com o IXC Provedor** para trazer clientes e sinal das ONUs.
- **Multiempresa**: vários provedores na mesma instalação, cada um com seus dados isolados.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Back-end | Python, Django 5.2, PostgreSQL |
| Front-end | JavaScript, Leaflet, Mapbox/OpenStreetMap, PWA com service worker |
| Segurança | django-axes (bloqueio de tentativas), rate limiting, CORS, perfis de acesso |
| Dados | pandas e openpyxl (planilhas), lxml (KML/KMZ), fpdf2 (relatórios em PDF) |
| Infra | Vercel, PostgreSQL (Neon), versão Android |
| Qualidade | cerca de 500 testes automatizados com pytest |

## Autor

Feito por **Marcelo Castro** · [LinkedIn](https://www.linkedin.com/in/castrox1) · [GitHub](https://github.com/castrox-dev)

Quer ver o sistema funcionando? Fale comigo pelo LinkedIn.

---

<sub>© 2026 Marcelo Castro. Todos os direitos reservados.</sub>
