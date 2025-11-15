# Análise de Ameaças Cibernéticas Globais (2015–2024)

## Descrição  
Notebook que realiza uma análise exploratória de dados (EDA) sobre incidentes de segurança cibernética globais entre 2015 e 2024. O objetivo é identificar padrões e tendências em tipos de ataques, vulnerabilidades exploradas, setores mais afetados e impacto financeiro.

## Principais Análises  
- Limpeza e preparação dos dados;  
- Evolução temporal dos ataques (por ano);  
- Distribuição geográfica dos incidentes;  
- Tipos mais comuns de ataques (ex: phishing, malware, ransomware);  
- Vulnerabilidades mais exploradas;  
- Setores (indústrias) mais visados pelas ameaças;  
- Estimativa de perdas financeiras associadas a cada incidente;  
- Eficácia de mecanismos de defesa (firewalls, criptografia, etc.).

## Tecnologias Utilizadas  
- Python  
- Pandas, NumPy para manipulação de dados  
- Matplotlib / Seaborn / Plotly para visualizações  
- (Se houver) bibliotecas adicionais para mapeamento geográfico como GeoPandas ou Folium  

## Instruções para Executar  
1. Abra o notebook no Google Colab;  
2. Certifique-se de ter acesso ao dataset (se estiver hospedado no Google Drive, monte-o no Colab);  
3. Execute as células em sequência para reproduzir a análise;  
4. Para gerar os gráficos, mantenha as dependências instaladas (ex: `!pip install pandas seaborn matplotlib`).

## Resultados Esperados  
- Gráficos de linha mostrando a evolução anual dos ataques;  
- Barras comparativas de tipos de ataque e vulnerabilidades;  
- Mapas ou heatmaps para ilustrar a distribuição geográfica;  
- Insights sobre quais regiões ou indústrias são mais vulneráveis;  
- Análise de custo financeiro das ameaças para diferentes anos.

## Conclusões e Insights  
- Identificação de possíveis picos de ataques em certos anos;  
- Vulnerabilidades críticas que requerem atenção prioritária;  
- Mecanismos de defesa subutilizados ou pouco eficazes;  
- Recomendação de práticas para fortalecer a segurança com base nos dados históricos.

## Futuras Extensões  
- Construção de modelos preditivos para antecipar ataques futuros;  
- Aplicação de técnicas de Machine Learning para classificação de incidentes;  
- Integração de fontes de dados externas (ex: relatórios de segurança, CVEs);  
- Dashboard interativo para visualização em tempo real.



