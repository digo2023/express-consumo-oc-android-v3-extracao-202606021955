# EXPRESS CONSUMO OC - Android Nativo V3 Extração Corrigida

Versão corrigida para resolver o erro: **Poucos registros extraídos**.

Correções principais:

- Extração do analítico refeita em modo robusto.
- O app não depende mais de linha perfeita no PDFBox Android.
- Agora busca o item no texto completo e recupera DATA/TURNO pelo contexto anterior.
- Mantém a leitura correta da coluna **Qtde. Prevista**.
- Evita pegar per capita, refeições estimadas ou unidade como quantidade.
- Mantém PDF pelo Meus Arquivos e escolha de pasta de saída.
- Mantém relatórios: consumo semanal, faltantes, sobras e Excel.

Fluxo:

1. Escolha o PDF da Requisição Analítica original.
2. Escolha o PDF da Ordem de Compra.
3. Escolha a pasta de saída.
4. Informe o período.
5. Clique em Gerar Consumo Semanal ou Conferir Ordem de Compra.

## GitHub Actions

Vá em:

Actions > Build APK Android Nativo - Express Consumo OC > Run workflow

O APK será publicado em Artifacts.
