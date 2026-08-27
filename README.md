## Kairos <img alt="ML" src="https://img.shields.io/badge/Machine-Learning-blue?style=for-the-badge&logo=ML&logoColor=white" />  <img alt="tensorflow_keras" src="https://img.shields.io/badge/TensorFlow-Keras-purple?style=for-the-badge&logo=tensorflow&logoColor=white" /> <img alt="python" src="https://img.shields.io/badge/Python-red?style=for-the-badge&logo=python&logoColor=white" />
### Esse projeto visa observar e identificar a falta de foco ou não do usuário com o fito de registra as observações em um database para análises futuras

<img width="1885" height="787" alt="Captura de tela 2026-08-27 154024" src="https://github.com/user-attachments/assets/9c09fe02-5b03-42f8-8dd9-0aafa195e44c" />


## Tabela de conteúdos
- [Concepção do software](#concepção-do-software)
- [Como funciona](#como-funciona)
- [Como utilizar](#como-utilizar)

# Concepção do software
Esse projeto foi pensando para um trabalho acadêmico relacionado ao Tensorflow Keras e redes neurais. Tendo isso em vista, eu idealizei um programa que auxiliasse pessoas comuns e pessoas da área da saúde na identificação de pessoas com a habilidade de concentração debilitada.

Para isso, eu criei um modelo de rede neural personalizado com o $\color{blue}{Google \space Teachable \space Machine }$. O modelo conta com 6 classes distintas, que são as seguintes:
- Focado (a) ----> 215 imagens
- Cabeça inclinada ----> 170 imagens
- Sonolento (a) ----> 135 imagens
- Olhando para o lado ----> 286 imagens
- Usando celular ----> 162 imagens
- Ausente ----> 40 imagens

O dataset do modelo próprio contou com uma variedade de características. A seguir estão os dados com mais detalhes:
- 3 pessoas adultas
- 10 pessoas jovens-adultas
- 7 pessoas do sexo feminino
- 3 pessoas do sexo masculino

Além de outras diversidades, como pessoas com ou sem óculos, cabelos curtos e longos e pessoas com diferentes tons de pele. Vale ressaltar que é importante haver essa diversidade no *dataset*, tendo em vista que, dessa forma, o modelo de rede neural poderá generalizar e gerar saídas pertinentes, ainda que a entrada seja inédita.

# Como funciona
Quando o botão de inciar monitoramento for clicado, o OpenCV irá capturar 10 frames a cada segundos. Então, cada fotografia capturada será processada e receberá uma classificação pela rede neural. Assim, tanto a classificação quanto a porcentagem de confiança serão impressas na fotografia para que a imagem seja entregue ao paciente.


<img width="1872" height="782" alt="image" src="https://github.com/user-attachments/assets/8d6c6cad-62d4-40e8-a55b-a014465a7aae" />

Outras opções também disponíveis são de enviar relatórios via e-mail. Para isso, é necessário haver conexão com internet e digitar um e-mail válido como destinatário.

# Como utilizar
