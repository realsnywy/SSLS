# SSLS - Snywy's Silly Little Script

<p align="center">
  <img src="SSLS.svg" width="150" alt="SSLS Logo">
</p>

Um utilitário de automação modular em PowerShell projetado para configurar o Windows 11 (e 10) rapidamente após uma formatação. Instale seus programas favoritos, aplique otimizações de sistema e acesse atalhos úteis com facilidade.

> **Nota:** Projeto **pausado** e de "uso ultra-pessoal", feito para as minhas necessidades. Parei de usar o Windows no dia a dia, então não há mais desenvolvimento ativo — talvez eu faça um rework para Linux no futuro, mas sem prazo nem garantia. O código atual continua disponível e funcional para Windows.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b7db595d-48ce-427f-a87f-686ded2a3ce1" alt="Programas" width="45%"/>
  <img src="https://github.com/user-attachments/assets/daf03a14-4dfe-436f-bdd1-ae8921830afe" alt="Otimizações" width="45%"/>
</p>

## 🚀 Funcionalidades

* **Instalação em Massa (Estilo Ninite):** Selecione múltiplos programas de uma lista curada e instale tudo de uma vez via `winget`.
* **Tweaks de Sistema (Windows 11 Ready):**
  * Restauração do Menu de Contexto Clássico.
  * Modo de Desempenho Máximo (Ultimate Performance) e Power Throttling.
  * Debloat (Remoção de Bing, Telemetria, Relatório de Erros e Sugestões).
  * Otimizações de Input Lag (Mouse, Tela Cheia e HAGS).
  * Ajustes de Privacidade, Rede e Visual (Modo Escuro, Transparência).
* **Atalhos Rápidos:** Acesso direto a configurações profundas do Windows (Ativação, Apps Padrão, etc.).
* **Extras e Manutenção:**
  * Executor de comandos manuais.
  * Criação automática de Ponto de Restauração antes de aplicar mudanças.
* **Recurso de Reversão (Undo):** Aplicou um tweak e não gostou? O script possui um botão dedicado para **desfazer** as alterações.
* **Multi-idioma:** Suporte a troca de idioma em tempo real via arquivos JSON.

## 🛠️ Como Usar

Não é necessário instalar dependências manualmente (o script verifica e instala o `winget` se necessário).

1. Baixe o executável **`SSLS_Setup.exe`** mais recente na aba [Releases](https://github.com/realsnywy/SSLS/releases).
2. Execute o instalador.
   * O script solicitará permissões de Administrador automaticamente para realizar as modificações.
3. Navegue pelas abas, selecione os Softwares ou Otimizações desejadas.
4. Clique no botão **Iniciar** (Verde) para aplicar.

## 📦 Softwares Incluídos

A lista utiliza o repositório oficial do Windows Package Manager (Winget) e inclui softwares das seguintes categorias:

* **Internet** (Navegadores, Comunicação)
* **Multimídia** (Players, Editores de Áudio)
* **Gráficos** (Editores de Imagem, Ferramentas 3D)
* **Jogos** (Launchers, Otimizadores)
* **Dev** (IDEs, Git, Node, Python)
* **Sistema** (Compactadores, Ferramentas de ISO, Drivers)

## ⚠️ Aviso Legal

Este script altera configurações do registro do Windows e instala softwares de terceiros. Embora tenha sido testado para ser seguro e inclua opções de reversão, **use por sua conta e risco**. O script tenta criar um Ponto de Restauração automaticamente antes de aplicar alterações por segurança.

---
*Feito para tornar a formatação menos dolorosa.*
