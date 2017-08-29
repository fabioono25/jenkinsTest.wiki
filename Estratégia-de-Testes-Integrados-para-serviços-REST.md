Com a adoção de serviços REST alinhados a estratégia de Microserviços, amplamente difundidos pela comunidade de desenvolvedores, percebemos nos resultados do desenvolvimento a geração de diversos artefatos independentes. Do ponto de vista das diversas APIs geradas, surge cada vez mais a necessidade da realização de testes automatizados das mesmas. A estratégia que demonstrarei a seguir envolve a adoção de ferramentas para testes de integração. 

O objetivo é que, no momento que seja feita a subida dos fontes para o controlador de versão, automaticamente os mesmos sofrerão download e será executado todo um fluxo de testes automatizados, apontando algum problema tanto de ordem estrutural da API, quanto de retorno dos dados esperados em si.

Para isso, fiz uso das seguintes tecnologias/ferramentas:
•	Web API: usado como a API que sofrerá os testes;
•	IIS: onde ficará hospedado o serviço REST;
•	GitHub: uma conta para subir os fontes, utilizando os testes de repositório de dados;
•	NPM: gerenciador de pacotes;
•	Postman: geração das chamadas diretas para a API;
•	Newman: ferramenta de linha de comando para o Postman (ajuda no trabalho com as collections do Postman);
•	Jenkins: servidor de automação, para auxiliar nas execuções dos testes.

Observação: Para esta solução não explico a instalação/configuração de todas as ferramentas acima. Procurei utilizar as instalações e configurações padrão para as mesmas.

Passo 1: serviços REST (WebAPI)
Criamos um Web API em .NET Core para testes e publicamos no IIS:

![img1](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAvVAAAAJDc3Y2EyODc3LTcwYzUtNGNhZC05MTQ1LTIyMDk2MDIzOGU3ZQ.png)

Segue retorno padrão do GET:

![img2](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA2XAAAAJGJlMDRhYTA4LWQxMjAtNDk0NC1hZTA5LTQ3YjM2YWUzNzEyYw.png)

Passo 2: montagem dos casos de teste (Postman + script)

A ferramenta do Postman é muito eficiente para a execução de scripts REST. Mais que isso, oferece-nos a oportunidade de executar testes automatizados de chamadas dos mais diversos verbos (GET, POST, PATCH, PUT, DELETE, etc). Além disso, permite-nos a organização dos scripts desenvolvidos em Collections.
No exemplo a seguinte, criamos um script de GET:

![img3](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAxPAAAAJDMyZDFiY2ZjLTBkZDgtNDBmZC1hNmRjLTM0YjdjZTNkZTZjYg.png)

A aba “Tests” nos permite a execução de diversos tipos de testes. Perceba no exemplo que efetuamos testes de velocidade de retorno da chamada, e testes referentes aos valores esperados de retorno:
 
A idéia é salvar o script em uma collection e, em seguida, utilizar a ferramenta de export do Postman. O resultado da exportação será um arquivo extensão json, que você gravará em um diretório para o próximo passo, por enquanto:

![img4](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAoPAAAAJDc1OGRmNjczLTRlNzYtNGUxYy04ODFlLTYxZTM2MDhkOGMxOA.png)

Passo 3: utilização do Newman para rodar os casos de testes
O Newman é uma ferramenta de linha de comando que funciona muito bem para a execução dos scripts de testes gerados pelo Postman. A partir da instalação do Newman via npm, o mesmo ficará disponível para a execução dos testes. Entre no diretório onde o arquivo json gerado no passo anterior foi salvo e rode o comando:
newman run arquivoDeTeste.json
O resultado será no formato similar ao exemplo abaixo. Neste exemplo, foram executados 4 testes, um dos quais falhou (era esperado o resultado “value2” no segundo item do retorno):

![img5](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAsDAAAAJGI1MmVkOGQ0LTdmMDQtNDJiMC04YTE4LTkzMjM3ZmFkM2IxYQ.png)

Passo 4: Criação das Jobs no Jenkins

Premissas: para fazer esse teste, será necessário que você tenha um repositório montado no GitHub, na qual você possa subir os fontes do projeto (pode ficar a vontade para usar a Web API de exemplo que criei).
A ferramenta do Jenkins é poderosa, no que refere-se a automação de alguns processos. Trabalharemos com ela para orquestrar as seguintes ações:
•	Verificação de subida de alteração em determinado repositório do git;
•	Download dos fontes para um diretório pré-determinado;
•	Publicação no diretório de destino da aplicação;
•	Rodar os testes integrados;
•	Exibir em um pipeline de processos.

Como primeiro passo, após instalado e execução do Jenkins localmente, será necessário a criação de dois Jobs:
1.	Teste Jenkins: que executará os testes integrados de API. Para funcionar, crie um Novo Job, do tipo free-style e execute a seguinte configuração:

![img6](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAxPAAAAJDhhOWE3NDM0LTc4ZWItNGI2OS04ODliLWIzMmM0ZTExMTJhNw.png)
 
Observações:
•	Por algum motivo, mesmo com o diretório do npm presente no Path das variáveis de ambiente, precisei referenciar o aplicativo do Newman apontando para o caminho completo;
•	O arquivo json deverá estar dentro do workspace do Jenkins, que fica localizado geralmente no diretório C:\Program Files (86)\Jenkins\workspace\Teste Jenkins;
•	Caso queira que o jenkins funcione em uma porta diferente da 8080 (que conflita geralmente com o Skype, modifique o arquivo C:\Program Files (x86)\Jenkins\jenkins.xml adicionando o comando abaixo:
<arguments>-Xrs -Xmx256m -Dhudson.lifecycle=hudson.lifecycle.WindowsServiceLifecycle -Dfile.encoding=UTF-8 -jar "%BASE%\jenkins.war" --httpPort=9090 --webroot="%BASE%\war"</arguments>
•	No comando acima existe uma parte –Dfile.encoding=UTF-8. Coloque-a também na chamada, para evitar caracteres estranhos na saída de console do Jenkins.
O serviço criado ficou assim (criei uma pasta no Jenkins para organizar melhor os Jobs):

![img7](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAq9AAAAJGQ1MmRmYzFmLTdlMGQtNDNhZi05MTJmLWY3MzYxODk4MjBjYw.png)

Uma vez criado o job, execute-o. A saída de console gerada será mais ou menos parecida com o exemplo abaixo (uma cópia da nossa execução via console):

![img8](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAzfAAAAJGJmNGRiYjQyLWY3Y2YtNGEwYy1iMGFhLWMzMDI3NThlMGVmNA.png)

2.	Job de Verificação de Mudanças: responsável pela verificação de alterações no Git. Para o funcionamento, será necessária instalação do Git plugin:

![img9](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA08AAAAJGU2MDFhMjRiLTI4ZDctNDhmYS05OTk5LTYwNDMwNDAwNDA0Ng.png)

Crie mais um job, estou chamando de Verify Changes, e efetuei as seguintes configurações:
Configuração para chamar o repositório do git: 

![img10](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAvVAAAAJDAxMzg3NjEwLWRkOGEtNDE1NS05OWM3LWQzYmVjNDRjN2EzYg.png)
 
Comando para visualizar qualquer modificação efetuada no Git:

![img11](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAArjAAAAJGViZjg2MzE4LTljYjAtNDI5OS1hZTFlLWFiY2E5OTM4MDZmMw.png)

Ação de publicação para o diretório C:\Temp\Publish (que está mapeado pelo meu IIS):

![img12](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAtMAAAAJGRhMjY2NWU1LWQyZmYtNDZjZi05ZTk5LTdmZjkwMGQ4M2Q4OQ.png)

Após a execução deste passo, executarei a job que criamos anteriormente (Teste Jenkins):

![img13](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAzgAAAAJDVkMWQ3MjE3LWVjZjgtNGMyNC1hODJhLTkwODA0YmYyNjUwNA.png)

O resultado será o seguinte:

![img14](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAznAAAAJGRmNDY5Y2FkLTMwZDYtNGZhOC1hNTAyLWYzZGM2ZTg3ODRjYQ.png)

Passo 5: Criação do Pipeline de Execução no Jenkins
No passo anterior criamos toda a estrutura de execução dentro do Jenkins. Existe uma forma de tornar a visualização da execução mais fácil, através de um pipeline pré-configurado. Para isso, instale os plug-ins abaixo:

![img15](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAoHAAAAJGYwZDFiZjdkLTVhZDktNGUxNy04MTU3LTk4MGVhODAyYjBmYg.png)

![img16](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAngAAAAJDFkZTUwN2NkLTQxM2EtNGRiMC1iMzIxLWVkZDY5NDliOTQ4MA.png) 

Uma vez instalados e reiniciado o serviço do Jenkins, é possível criar um pipeline. Dentro da tela de visualização dos Jobs, clique em Nova Visualização:

![img17](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAs0AAAAJDgxNTc4N2U1LTI0MDctNDNhYS1iNzk1LWVjYWQzYmRlZmI0NQ.png)

Selecione a opção de Build Pipeline View:

![img18](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAw8AAAAJGQ2YzA1YzIyLTczMzMtNDliNC1iMTI1LTVhZjVhYzUyMzAyNw.png)

Dentro do Pipeline Flow, selecione o ponto de início do processo (no caso a job Verify Changes):

![img19](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAmgAAAAJDQyM2Q2ZjRlLThmN2EtNGEwMi04YjhmLTBmMTIyNzI5Njk3Zg.png)

O resultado será similar ao abaixo. Como foi feito o relacionamento de um processo ao outro (job Verify Change chamando Teste Jenkins, na ação de pós-build), ambos estarão relacionados:

![img20](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAArEAAAAJGU1YzA4NTYzLTAyOTgtNDdkYS1iMGE2LWZkNDVkZDBiNGM0Ng.png)

Passo 6: Testes
Uma vez configurado todo o ambiente, o teste é simples. Apenas faça uma modificação no código do ValuesController.cs:

![img21](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA0_AAAAJGQyZTY2NDhmLTg3Y2EtNDg5MS1iY2UwLTJiZGE2ZDhkZTg4ZA.png)

Execute os comandos de commit do git:
git add .
git commit -m "commit teste"
git push

![img22](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAApUAAAAJGUxNTBiYzBmLTk3MmItNGY5Yi1iNmIzLWVhMWY3YzQ0MmY0NQ.png)

![img23](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAwxAAAAJDFkNWU2NjFmLTRkNTYtNGViOC05YWM5LTdhODkxMDRlMDJjMQ.png)

Após alguns segundos será notado o início da execução do processo no Jenkins:

![img24](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAwKAAAAJGRhOTM3ZmIzLTM0YjAtNDIzMi1hZmFjLWRiMDVkYThmMDRiNw.png)

Perceba no pipeline a execução acontecendo:
 
![img25](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAvyAAAAJDE1NzMyMDc5LWY4NmItNDE0MS05ODJkLWI0Y2FlNDViYWFmYg.png)
 
A verificação e publicação dos itens foi efetuada com sucesso, iniciando os testes de chamada da API:

![img26](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAtrAAAAJGFkMTM1MmU4LTczMTYtNDZkNC04YWQ2LTA3ZjM3NGQ0ZjhmNw.png)
 
Testes de chamada da API efetuados com sucesso:

![img27](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAzQAAAAJGZjMWEwMjQzLTIzZGQtNGJkMy05ZDYwLTQ5NjU2ZDRhOWZmNQ.png)

Resultado dos testes no Jenkins:

![img28](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAovAAAAJGRmOTFjZmIzLTE5ZGEtNDY4Mi1hZDhlLTg5NGUzOWM2MzYzNg.png)

Como estratégia, podemos trabalhar com a ampliação dos cenários de testes e validações, assim como a integração dos trabalhos por meio das builds efetuadas, independentes de plataforma ou linguagem de programação.
O resultado da solução acima é que podemos utilizar diversos pipelines de integração, sendo possível analisar em tempo real a saúde de APIs das diversas aplicações que temos nos clientes.

