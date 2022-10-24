# Utilização do readDiag no ambiente de computação do CPTEC

## Para usar o ambiente via linha de comando na máquina Egeon:

1. Login Egeon;
2. Carregar o ambiente com o comando `source /home/carlos.bastarz/miniconda3/envs/readDiag/bin/activate`;
3. Abrir o prompt do Python/IPython para uso.

## Para usar o ambiente pela interface do Jupyter da máquina Egeon através do localhost:

1. Login Egeon;
2. Carregar o ambiente com o comando `source /home/carlos.bastarz/miniconda3/envs/readDiag/bin/activate`;
3. Executar o comando `jupyter-notebook --no-browser` (no terminal será informado o endereço `http://localhost:YYYY/`, onde `YYYY` representa a porta onde o Jupyter está sendo executado e ela pode variar, eg., `8888`);
4. Na sua máquina local (localhost), execute o comando `ssh -N -f -L localhost:XXXX:localhost:YYYY usuario@egeon`. No comando, deverá ser indicada uma porta `XXXX` (eg., `8890`) para a qual será redirecionada a porta `YYYY` da Egeon;
5. Acesso o endereço pelo seu navegador local: `localhost:XXXX`