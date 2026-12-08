# ⚙️ Arquitetura e Hardware — Juice OS Touch [Blueberry]

Este documento descreve a estrutura técnica do sistema operacional e os componentes de hardware recomendados para a montagem do dispositivo móvel.

---

## 🧠 Arquitetura do Sistema ("Linux Seco")
O **Juice OS Touch [Blueberry]** foi projetado para máxima velocidade, baixo consumo de memória e zero bloatware (programas inúteis).

*   **Núcleo (Kernel):** Linux Kernel puro (compilado sob medida sem drivers desnecessários).
*   **Userland / Comandos:** BusyBox (reúne as ferramentas essenciais do Linux em um único executável ultra-leve).
*   **Servidor Gráfico:** Wayland / Xorg minimalista otimizado para telas de toque.
*   **Interface Gráfica (UI):** Plasma Mobile / Shell customizado em tela cheia para navegação por gestos.
*   **Sistema de Arquivos:** SquashFS / Ext4 otimizado para leitura rápida em cartões MicroSD.

---

## 📱 Lista de Hardware Oficial (Protótipo v1)
Para montar o smartphone rodando o **Juice OS Touch**, utilizamos placas abertas (SBC) com suporte total a drivers Linux:

| Componente | Especificação Recomendada | Função no Aparelho |
| :--- | :--- | :--- |
| **Placa Principal (CPU/RAM)** | Raspberry Pi 4 (4GB RAM) ou Radxa Zero 3W | Cérebro do celular, Wi-Fi e Bluetooth. |
| **Tela Touch** | Display LCD IPS 4.3" ou 5" (Conexão DSI) | Tela sensível ao toque capacitivo. |
| **Alimentação** | Módulo UPS HAT + Bateria LiPo 3.7V (3000mAh+) | Bateria recarregável e gerenciamento de energia. |
| **Armazenamento** | Cartão MicroSD 32GB Classe 10 / A1 | Onde o Juice OS Touch fica instalado. |
| **Conectividade Móvel (Fase 2)** | Módulo 4G LTE SIM7600G-H (Opcional) | Ligações telefônicas, SMS e dados móveis. |
| **Carcaça** | Case impresso em 3D (PLA ou PETG) | Estrutura física do smartphone. |

---

## 🚀 Metas de Desempenho
*   **Tempo de Boot:** Menos de 5 segundos até a tela de bloqueio.
*   **Uso de RAM em repouso:** Abaixo de 350 MB.
