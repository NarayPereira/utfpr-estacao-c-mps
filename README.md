# Estação C — MPS | Supervisão de Processos

Projeto acadêmico da disciplina **Supervisão de Processos**, no curso de **Tecnologia em Automação Industrial — UTFPR**.

Implementação didática da **Estação C (MPS)**, com lógica sequencial em CLP virtual, simulação de sensores e atuadores, diagnóstico de falhas e supervisão por IHM.

## Tecnologias utilizadas

- **CODESYS 3.5**: programação do CLP virtual em Ladder (LD) e Structured Text (ST).
- **CODESYS Control Win V3 x64**: runtime do CLP no Windows.
- **OPC UA**: comunicação entre o CLP e o supervisório.
- **Node-RED**: aquisição de variáveis, comandos e lógica de integração.
- **FlowFuse Dashboard 2.0**: interface de supervisão (IHM).
- **Docker Compose**: execução isolada do Node-RED.
- **Git e GitHub**: versionamento e backup do projeto.

## Arquivos do repositório

```text
.
├── Estação-C-Implementado-3.project  # Projeto CODESYS
├── json/
│   └── Estacao_C.json                # Exportação dos fluxos Node-RED
├── docker/
│   └── docker-compose.yml            # Configuração do contêiner Node-RED
└── README.md
```

Arquivos de compilação e temporários do CODESYS não são necessários para o versionamento.

## Arquitetura

```text
CODESYS (PLC_PRG + simulação + diagnósticos)
        │
        │ OPC UA — porta 4840
        ▼
Node-RED em contêiner Docker
        │
        ▼
FlowFuse Dashboard 2.0 (IHM)
```

O Node-RED utiliza o endpoint OPC UA **`opc.tcp://host.docker.internal:4840`** para acessar o CODESYS no computador Windows.

## Execução

1. Instale e configure o **CODESYS Control Win V3 x64** e abra o arquivo `Estação-C-Implementado-3.project`.
2. Confirme que a aplicação está carregada e executando no runtime virtual.
3. No **CMD** do Windows, entre na pasta `docker` deste repositório e execute:

   ```cmd
   docker compose up -d
   ```

4. Acesse o editor Node-RED em `http://localhost:1885`.
5. Importe o arquivo `json/Estacao_C.json` no Node-RED, caso os fluxos ainda não estejam presentes, e clique em **Implementar**.
6. No **Dashboard 2.0**, confira o endereço configurado para a página da IHM. O caminho pode variar conforme as versões e os ajustes realizados.

**Atenção:** o volume `estacao_c_nodered_data` preserva os dados do Node-RED no Docker. A exportação JSON é o backup versionado dos fluxos, não um backup integral do volume. Evite importar os mesmos fluxos repetidamente sem antes verificar as páginas e os caminhos existentes.

## Sequência de operação

O controle utiliza as etapas **E12 a E21** do GRAFCET. A lógica contempla os movimentos da mesa giratória, segurador pneumático, furadeira e verificador de profundidade, com retorno ao estado de espera.

As etapas **E19** (furo aprovado) e **E20** (furo reprovado) são alternativas, de acordo com o sensor de verificação; não são executadas obrigatoriamente no mesmo ciclo.

O programa `PRG_SIM_MPS` simula os retornos dos sensores para ensaios em CLP virtual, sem dispositivos físicos conectados. Os tempos da simulação são didáticos.

## Supervisão e diagnóstico

A IHM permite acompanhar, conforme as variáveis disponíveis via OPC UA:

- Conectividade e estado operacional.
- Etapa atual do GRAFCET.
- Sinais de sensores e atuadores.
- Solicitação de START e RESET.
- Alarmes de diagnóstico **F01 a F04**.
- Indicadores de disponibilidade monitorada.

Os diagnósticos representam falhas de posicionamento ou tempo nos movimentos da mesa, do segurador, da furadeira e do verificador.

**Exemplo de ensaio:** a falha **F03** foi reproduzida na simulação ao impedir a confirmação do sensor `MP_FURB` na etapa E14. O CODESYS indicou `TMO_F03 = TRUE` e `HMI_AL_F03 = TRUE`. Os demais cenários exigem validação individual.

## Limitações e observações

- Projeto **acadêmico e virtual**; não é uma solução pronta para operação de máquinas reais.
- A simulação não substitui sensores, proteção de máquinas nem validação de segurança funcional.
- A atualização da IHM pode não capturar visualmente todas as etapas rápidas do GRAFCET.
- A detecção de perda de conexão OPC UA e os comandos de reset devem ser validados antes de qualquer uso fora da bancada virtual.
- O indicador de disponibilidade não representa, por si só, um OEE industrial completo.

## Autoria e finalidade

Projeto desenvolvido para fins acadêmicos na **UTFPR**, na disciplina **Supervisão de Processos**.
