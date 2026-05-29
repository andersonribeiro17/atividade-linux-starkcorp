# SA2 – Atividade 1 – Administrando Linux Server

## Objetivo

Realizar a criação e administração de um servidor Linux utilizando Amazon Linux 2023 no AWS Academy, aplicando conceitos de administração de sistemas Linux.

---

# Ambiente Utilizado

* AWS Academy
* Amazon EC2
* Amazon Linux 2023
* SSH
* Windows CMD

---

# Configuração da Instância

| Item                | Configuração      |
| ------------------- | ----------------- |
| Sistema Operacional | Amazon Linux 2023 |
| Memória RAM         | 2 GB              |
| Processadores       | 2 vCPU            |
| Disco               | 10 GB             |
| Interface Gráfica   | Não instalada     |

---

# Atividades Realizadas

* Criação da instância EC2
* Acesso remoto via SSH
* Configuração da senha root
* Criação da pasta `/departamentos`
* Criação do arquivo `guide.txt`
* Configuração de permissões `644`
* Criação de usuários Linux
* Criação do grupo `colaboradores`
* Associação dos usuários ao grupo
* Configuração do sistema sem ambiente gráfico

---

# Explicação da Permissão 644

```bash
rw-r--r--
```

* 6 = leitura e escrita para o proprietário
* 4 = somente leitura para grupo
* 4 = somente leitura para outros usuários

---

# Usuários Criados

| Usuário  | Grupo         |
| -------- | ------------- |
| ted      | colaboradores |
| barney   | colaboradores |
| marshall | colaboradores |

---

# Estrutura do Projeto

```text
atividade-linux-starkcorp/
│
├── README.md
├── relatorio/
├── prints/
└── comandos/
```

---

# Evidências

Os prints da execução da atividade estão disponíveis na pasta `prints`.

O relatório completo em PDF está disponível na pasta `relatorio`.

---

# Competências Desenvolvidas

- Administração Linux
- AWS Academy
- Amazon EC2
- SSH
- Gerenciamento de Usuários
- Gerenciamento de Grupos
- Permissões Linux
- Sistema de Arquivos
- Segurança de Acesso
- Administração de Servidores

# Conclusão

A atividade permitiu aplicar conhecimentos de administração Linux em ambiente cloud utilizando AWS Academy e Amazon Linux 2023.

Durante o laboratório foram realizadas tarefas de gerenciamento de usuários e grupos, configuração de permissões de arquivos, acesso remoto via SSH e administração básica do sistema operacional.

Ao final da atividade foi possível validar o funcionamento do ambiente Linux em nuvem, consolidando práticas fundamentais de administração de servidores e segurança de acesso.
