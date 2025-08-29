Projeto do sexto semestre de Ciência da Computação da FEI sobre Modelagem de Software.

Descrição
Sua empresa foi contratada para modelar um novo sistema para votação eletrônica, 
chamado UE, dividido em dois módulos: de votação (UEv) e de gerenciamento (UEg)
Como estratégia, cada equipe na empresa será responsável por desenvolver um módulo 
da UE.
As informações disponibilizadas como requisitos iniciais são:
• Cada UEg deve suportar até 100 UEv vinculados a ele.
• Os UEv vinculados a um UEg devem ser cadastrados e validados.
• As ações no UEv para o eleitor são: confirmar número de inscrição, selecionar 
candidato, confirmar voto, selecionar candidato novamente, voto em branco, voto 
nulo.
o Cada UEv deve suportar eleições para até 8 cargos.
• As UEg deve: totalizar a quantidade de votos por UEv, disponibilizar a lista de 
candidatos e de eleitores em cada UEv.
o Os candidatos devem ser identificados por: cargo a que estão 
concorrendo, nome, apelido, número e fotografia.
§ Todas estas informações devem ser idênticas a cada UEv e 
fornecidas pela respectiva UEg.
o Os eleitores são identificados por número do documento e nome, 
Opcionalmente, o eleitor pode possuir uma foto cadastrada.
o Os resultados devem ser apresentados em forma de tabelas ou gráficos, 
separados por UEv e totalizados. Também devem ser contabilizados os 
votos brancos e nulos, bem como reportados os eleitores ausentes.
• UEv e UEg devem assegurar a impossibilidade de que mesmo eleitor vote duas 
vezes, na mesma UEv ou em UEv diferentes.
• Após autenticada e carregada pela UEg, uma UEv deve funcionar de forma 
autônoma, sem a necessidade de conexão com a UEg. Apenas para o envio dos 
voto apuradas a UEv deve solicitar uma nova comunicação.
Os requisitos apresentados devem ser detalhados pela sua empresa conforme as boas práticas de 
levantamento de requisitos. Novos requisitos podem e devem ser inseridos nesta lista