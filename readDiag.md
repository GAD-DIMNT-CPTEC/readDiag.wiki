# Utilização do readDiag nas máquinas do CPTEC

Nesta Wiki, estão documentos os procedimentos necessários para a utilização do readDiag nas máquinas Itapemirim e Egeon do CPTEC. O manual de uso do readDiag está disponível (em português e inglês) no site do projeto em https://gad-dimnt-cptec.github.io/readDiag/.

## Itapemirim

Para usar o ambiente via linha de comando na máquina Itapemirim:

1. Login Itapemirim;
2. Carregar o ambiente com o comando `source /scripts/das/conda/envs/readDiag/bin/activate`;
3. Abrir o prompt do Python/IPython para uso.

Para usar o ambiente pela interface do Jupyter na máquina Ilopolis:

1. Acessar o host ilopolis.cptec.inpe.br;
2. Abrir um novo notebook com o kernel `readDiag`:
![Screenshot from 2022-09-20 16-15-19](https://user-images.githubusercontent.com/18047029/191345336-5ea34908-6c59-429b-8944-829f03893fb1.png)
3. O novo notebook, já estará com o pacote readDiag V1.1.0 instalado:
![Screenshot from 2022-09-20 16-22-50](https://user-images.githubusercontent.com/18047029/191345856-9a003e47-6971-4ece-887a-524a0a9c02a4.png)

**Obs.:** É necessário que outra pessoa do grupo teste o ambiente pela linha de comando e pelo Jupyter da Ilopolis.

## Egeon

Para usar o ambiente via linha de comando na máquina Egeon:

1. Login Egeon;
2. Carregar o ambiente com o comando `source /home/carlos.bastarz/miniconda3/envs/readDiag/bin/activate`;
3. Abrir o prompt do Python/IPython para uso.

Para usar o ambiente pela interface do Jupyter da máquina Egeon através do localhost:

1. Login Egeon;
2. Carregar o ambiente com o comando `source /home/carlos.bastarz/miniconda3/envs/readDiag/bin/activate`;
3. Executar o comando `jupyter-notebook --no-browser` (no terminal será informado o endereço `http://localhost:YYYY/`, onde `YYYY` representa a porta onde o Jupyter está sendo executado e ela pode variar, eg., `8888`);
![Screenshot from 2022-09-20 17-06-15](https://user-images.githubusercontent.com/18047029/191353798-7fabb0f0-f539-4b10-81e3-25b473ff9468.png)
4. Na sua máquina local (localhost), execute o comando `ssh -N -f -L localhost:XXXX:localhost:YYYY usuario@egeon`. No comando, deverá ser indicada uma porta `XXXX` (eg., `8890`) para a qual será redirecionada a porta `YYYY` da Egeon;
5. Acesso o endereço pelo seu navegador local: `localhost:XXXX`