# Desafio DIO: Máquina Virtual Azure

Este repositório documenta o processo de criação e configuração de uma Máquina Virtual (VM) no Microsoft Azure, como parte do desafio proposto pela DIO para consolidar conhecimentos em computação em nuvem. O objetivo é demonstrar a capacidade de provisionar recursos na nuvem e documentar o processo de forma clara e estruturada.

## 1. Visão Geral do Projeto

Este projeto visa consolidar os conhecimentos na criação de Máquinas Virtuais no Azure, aplicando os conceitos aprendidos em um ambiente prático. O processo inclui a criação da VM, a configuração de rede, a conexão remota e a documentação detalhada de cada etapa.

## 2. Tecnologias Utilizadas

*   Microsoft Azure Portal
*   Máquina Virtual Windows Server 2022 Datacenter: Azure Edition - Gen2
*   Protocolo RDP (Remote Desktop Protocol)
*   Server Manager (dentro da VM)

## 3. Processo de Criação da VM

O processo de criação da Máquina Virtual foi realizado através do Portal do Azure, seguindo os passos básicos para provisionamento de uma VM Windows.

1.  **Início da Criação:** A partir da tela de Máquinas Virtuais, foi selecionada a opção para criar uma nova VM.
    ![Início da Criação da VM](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163121_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNDQyNg.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjFfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TkRReU5nLnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=UrvrcFpwlWuigXi747vRnLM9zcG5zP5hFDFlZ3Y4UpvGiDlrBc-LZxEi-~zCMHm4BuOzILYum-KW6z46AceWA8peISu1MqQQVsD0gAuSkkoJtXCOINnjOZ51PcCB2NJDkXt2KzIrUodIeDnyW87QS61gtaJOBZighUaw29rpLBaRBNaFassEncNVAbxNgoAcYTbYpK4w0c2lthdrP2j4LMFSJaYKaJZ6MeE4aLQUf3LOiQH4S1JzrXqQr1qSCxtlg~Sw8wdlgNx-myTs~O-suxqM~CK21IRXCffFVYnrt3TWRXTQiog~-f1rBSLQonSU4DnsBFDry4bNA7vbeFvHQw__)
    ![Seleção do Tipo de VM](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163122_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNDQzNw.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjJfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TkRRek53LnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=m1QpDePRxTWagla-fto94gB35R-2KW3kac1WFh62tBNMbUjfF5WoU1UIRqmgHc~KG1tFbYz2joFN4SW-lEwjxy0kDRYeUMrkrYp5t00Jc-yGzYcota4IaKqPdwgyoZih09wYeM9Xu7dqJYqQN27LKlkUQgSiN6C1sKXW8mUOFTFbtKySsGMUdGa-mQVUG7r9aq4B-13pTlIEWShq86RIjCll2fi9YJJmuAAhx74r3Ta2mFS~0QHIlydzxv4R7pThHU-RhA~TAhilNz9BOSdYWzx~IDW8eh-lhRAtXV8HqGBthSwjipwxj60Jk1Yd~LIko0SZFnY2uxNH8Psoftdahg__)

2.  **Configurações Básicas:**
    *   **Assinatura:** Azure subscription 1
    *   **Grupo de Recursos:** `myVM_group` (novo)
    *   **Nome da máquina virtual:** `myVM`
    *   **Região:** Brazil South
    *   **Imagem:** Windows Server 2022 Datacenter: Azure Edition - Gen2
    *   **Nome de usuário do administrador:** `azureuser`
    *   **Portas de entrada públicas:** RDP (3389) e HTTP (80) foram permitidas para acesso.
    ![Configurações Básicas da VM](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163123_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNDkyNA.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjNfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TkRreU5BLnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=DJnmxIPDKliiuNl1YNXRF1YQRPgyZ2WWqFT1DpD1wjRrnqtbxWZfFHA9f5DDLbegvHNwM0Wd9x7jACdTemv1epYVPhnPpRCNorpCXaxzM7FWhArCzi8GQbTOV2IDkzCYGHmcmnPDRrccK9Aw0vclSx3L754hDjwYWWS3GTpKkDplwmGlbSLD4R1SLzLiccUkg606j~HdH~PeF80ZCnjUKOGeVOoZPOZ6st3QC9-QOIqfDPlZ~U4eO9qr~v8p22shcBRzRzkj4WO7nbgQHHSxt~HB7D-PbPt4QLeSJbDB~H8Tuw-7R03XCTsGil4FV2RLqLSRppZE-gDaOjlKNSHBuw__)

3.  **Revisão e Criação:** As configurações foram revisadas, e a validação foi aprovada, com um aviso sobre as portas RDP abertas para a internet (recomendado apenas para testes).
    ![Revisão e Validação](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163124_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNTA0Mg.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjRfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TlRBME1nLnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=eyP4jFHKTGNZCtXNaKph4NLA~ZDJqST7lBcOpJBTWMPStTMdJIxezeP4LmNwgsLnKk2Pk2yj8DhOpFNWcB9MQnsTqRdS207tpuXmAAEuNaSO2v2DExq9OzJ2Ytn8ubaiucN2L1oF2nSixEaDItRnmi2ucOlIC7NLd~oUHgaw9i3URL-sFtSp8RgP4~6s1CIse-ODLQYMaLIxPRLQcJxNsgpm82CTgCfi3Whs0awZ~eaR~qb4zvO2lWpq7YvVaJtggSJ~pLKlwIK0SLTnmqUWgbyfzAkB7UZWihZDxb8-9IaxbyuiiS5vvTO8dEV8dGf7w7MfQhMPVVd3mRBzVosMYw__)

4.  **Implantação:** Após a validação, a VM foi criada e implantada no Azure.
    ![VM em Execução](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163125_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNTY0Nw.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjVfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TlRZME53LnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=Xsz9dYnObdu8ke7Y27ejBNW9tSSjbqIhXRfdEbbMwrsDxX1bhZwddnlEs2g~vwUX32TxQY8AEPQ1MC0fwe0ShNuYnectOftHrS~DOv0dszUesjB6N5xVNqWiAsUTWqHOKaFY5wsRU6bmWQjZhovEqSFVgrzDVozZj1W93UfKGpAVKZz~db0Hlm~bpZ6mHgW6KrCMha0fwxzonIZsUVYY4X1IqaJVagTLKxShmNwl70SNaT8cc3or0KO9xUhexEwyJquhK8XLF95Kuc1ARVV5QrT7D3swK7RZc2l4LwOsB-KF1UZ1sw9z3eyjfAVkRxQW1eI3K3xHhxkdS~JeM9ENBg__)

## 4. Conexão com a VM

A conexão com a Máquina Virtual foi realizada via RDP (Remote Desktop Protocol) utilizando o IP público da VM. Foi necessário aceitar o aviso de segurança da conexão remota.

![Aviso de Segurança RDP](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163125_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNTcyNA.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjVfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TlRjeU5BLnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=CK7SixPDGgOZZdXURZMJuZUrSWGMZPlUqTbPgls85Uhe42EclK0eSsnV1nXEYm2JgFzpQ6yI3DLdE6PcBDrEM9QnbMZGxq3B72v~ypJ8b7pQ5FPHjIfgSPj85ux2vEi51ncTZ7cjtsflpYT0FOq5zNpYbvOxEf-txqaizFY0g0iqoA4IIr7e5LAFZfoXlXyAMZdvDMoCFLoHgeKT4e7zO1a8Ut8SQND0G06rnU78RYFfOpSyDc2Io~IN3E3kgFMt5cCd8o5E4AvbPC9Ihdyg8vFzWAHB59tQpfat4gxd5vOl~sE4oTcWQKzIUGY3hKWW8FZ3-hdiJan37qbY9NPykA__)

Após a conexão, o Server Manager foi aberto, indicando o acesso bem-sucedido à VM.

![Server Manager na VM](https://private-us-east-1.manuscdn.com/sessionFile/p1GWU5jFkuFuQNEc4RM6rj/sandbox/RA0OMel0wNt7AolJClcnSr-images_1754064163126_na1fn_L2hvbWUvdWJ1bnR1L2ltYWdlcy9DYXB0dXJhZGV0ZWxhMjAyNS0wOC0wMTEyNTk1MQ.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvcDFHV1U1akZrdUZ1UU5FYzRSTTZyai9zYW5kYm94L1JBME9NZWwwd050N0FvbEpDbGNuU3ItaW1hZ2VzXzE3NTQwNjQxNjMxMjZfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwybHRZV2RsY3k5RFlYQjBkWEpoWkdWMFpXeGhNakF5TlMwd09DMHdNVEV5TlRrMU1RLnBuZyIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTc5ODc2MTYwMH19fV19&Key-Pair-Id=K2HSFNDJXOU9YS&Signature=K9YKIK0AwunKgjerbmFxnKSXmkcdpkW3Bt9BWlktJL4Dza1-mjAkgHrwBooi49UUl75gTsnFBobJEjy2coVS7y0bhheDDG7OMAXCGvDWU-dBQowRDghqBurxfieSjRZNyMl7ktq8NrS4lx3rrAAZSaLO8AZKpuG5Ku43LWA~BSFw~ydau3UYmw6jZiZd3Yj2qVCCaP9jiCFj9eoTREOuFlkUwNjT~rWJf6BSevfdCWcSBIOve5O86KDvNoMTgtm6MH0NiRqnYpodWxQeb1yKsJ5iY7KLKH5DdlRSY4oU7ddd46c-QzpIP7yecsqdJvFA-xlACOjSwqnAgA-dqkdI9g__)

## 5. Limpeza de Recursos (Importante!)

Para evitar custos desnecessários, é crucial excluir os recursos após a conclusão do desafio. Isso pode ser feito excluindo o Grupo de Recursos (`myVM_group`) criado, que removerá todos os recursos associados à VM.

## 6. Aprendizados e Desafios

Este desafio proporcionou uma experiência prática valiosa na criação e gerenciamento de Máquinas Virtuais no Azure. Os principais aprendizados incluem:

*   A facilidade de provisionamento de recursos na nuvem através do Portal do Azure.
*   A importância da configuração de rede e segurança (regras de porta de entrada).
*   A necessidade de gerenciar custos através da exclusão de recursos ou desligamento automático.

Não foram encontrados desafios significativos durante o processo, graças à clareza da documentação e da interface do Azure.

## 7. Capturas de Tela

As capturas de tela relevantes do processo estão organizadas na pasta `images`:

*   `Capturadetela2025-08-01124426.png`: Tela inicial de Máquinas Virtuais.
*   `Capturadetela2025-08-01124437.png`: Opções de criação de VM.
*   `Capturadetela2025-08-01124924.png`: Configurações básicas da VM.
*   `Capturadetela2025-08-01125042.png`: Revisão e validação da VM.
*   `Capturadetela2025-08-01125647.png`: VM em execução no portal.
*   `Capturadetela2025-08-01125724.png`: Aviso de segurança da conexão RDP.
*   `Capturadetela2025-08-01125951.png`: Server Manager dentro da VM.

## 8. Links Úteis

*   [Documentação Oficial: Criar uma máquina virtual do Windows no Portal do Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
*   [GitHub Quick Start - Repositório com Link para Aulas de Git e GitHub](https://github.com/github/quickstart)
*   [Documentação do GitHub - Guia completo para uso do GitHub](https://docs.github.com/)
*   [GitHub Markdown - Guia específico para Markdown no GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


