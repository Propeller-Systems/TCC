# PROPELLER SYSTEMS GE - GERENCIAMENTO EMPRESARIAL - TCC

O projeto consiste em facilitar o processo de gestão do funcionário e organizar eventos, momentos e datas importantes para a empresa.
O objetivo do projeto é tornar a gestão dos funcionários algo fácil, onde todas as principais funções estarão disponíveis na sua frente, com o máximo de simplicidade possível, tudo para não se tornar extremamente complicado e evitar que o usuário se perca.

A princípio, o site conta com uma tela de login simples, com os dados do usuário armazenados dentro de um banco MySQL.
<div align="center">
<img width="463" height="328" alt="Tela login" src="https://github.com/user-attachments/assets/73c919a6-dbd1-4f0b-b582-e2bab1da75ed" />
</div>
O usuário tem direito a entrar como gestor ou funcionário. Obviamente apenas se seu cadastro for designado aquele papel.

### Gestor
Como gestor, o usuário tem direito a:
- Verificar a situação geral da empresa ou equipe em relação aos usuários (total de funcionários, últimas contratações, etc.)
- Enviar avisos para um funcionário específico ou todos os usuários (posteriormente também a possibilidade de enviar para um setor específico)
- Cadastrar um novo funcionário
- Enviar documentos aos usuários
- Receber atestados dos usuários
- Verificar seus dados (área do perfil)

Ao logar, o gestor se depara com a área principal, onde pode dar uma visão geral da situação do time e visualizar as notificações de avisos ou notícias mais recentes.
<div align="center">
<img width="761,5" height="364" alt="image" src="https://github.com/user-attachments/assets/a70dbfbc-5c37-43cb-af5e-f2d1a0f8255f" />
</div>
Através da sidebar, o usuário poderá navegar entre diferentes páginas.

#### Avisos
Esta é a área de avisos, através dessa página que os gestores conseguem enviar avisos para os funcionários.
<div align="center">
<img width="704" height="272" alt="image" src="https://github.com/user-attachments/assets/344accb4-7a93-4ee9-aca8-845e75a8a0b0" />
</div>

Ao clicar no botão `+ Criar Notícia`, o gestor tem direito de enviar uma notícia a:
<table align="center">
  <tr>
    <td>
      <img width="266" height="203,33" alt="image" src="https://github.com/user-attachments/assets/f49e4ca7-8fbb-46f6-ada3-89e953801095" /> 
      <p align="center">Todos os funcionários</p>
    </td>
    <td>
      <img width="267" height="211,66" alt="image" src="https://github.com/user-attachments/assets/87ee2c07-333e-42c4-afef-b8de015897f1" />
      <p align="center">Funcionários específicos</p>
    </td>
  </tr>
</table>

#### Cadastro de Funcionários

Nesta página, o gestor consegue cadastrar novos funcionários ou novos gestores para a equipe.

Primeiro, é necessário que o gestor registre uma foto funcionário através de uma câmera instalada no local
Depois, adicionar os dados do novo usuário e pronto. O cadastro estará feito.
<div align="center">
<img width="624" height="353" alt="image" src="https://github.com/user-attachments/assets/ba704fb1-f396-4c0c-a933-ea5a62af3d62" />
</div>
<i>Obs: uma senha padrão é adicionada para usuário. Posteriormente, será adicionada uma função na qual ele poderá definir sua própria senha.</i>

O gestor tem acesso a todos os funcionários cadastrados, podendo editá-los ou excluí-los.

#### Documentos/Atestados
O gestor tem a opção de enviar documentos aos funcionários.
<div align="center">
<img width="640,5" height="354" alt="image" src="https://github.com/user-attachments/assets/68ce1e6b-8dfc-4073-928c-f3c4af383751" />
</div>

Deve-se adicionar um título, uma descrição e anexar o arquivo nas extensões permitidas

<div align="center">
<img width="458" height="301" alt="image" src="https://github.com/user-attachments/assets/582539bc-f79d-47d2-8b92-730bfc1cd636" />
</div>
