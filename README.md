# Teobaldo Tech | Central de Aplicativos e Sites

Portal web autocontido desenvolvido em **HTML5, CSS3 e JavaScript (ES6+)** para hospedagem, divulgação e distribuição de Progressive Web Apps (PWAs), projetos web e pacotes instaladores verificados com hash criptográfico SHA-256.

---

## Funcionalidades Principais

* **Vitrine Responsiva de Projetos:** Exibição organizada de aplicativos e sites com ícones, versões, plataformas suportadas e links de acesso direto.
* **Filtros por Plataforma:** Filtragem instantânea entre **Todos**, **Web / Site (PWA)**, **Windows (MSIX)** e **Android**.
* **Painel Integrado de Publicação:** Formulário interativo (`+ Hospedar Novo Site / App`) para cadastrar novos projetos diretamente na interface, com persistência local via `localStorage`.
* **Exportação Automática de Configuração:** Geração e cópia automática do bloco JSON atualizado (`defaultApps`) para atualização rápida do código-fonte no repositório.
* **Verificação de Integridade:** Suporte à exibição de hashes **SHA-256** (`SHA256SUMS.txt`) para validação dos pacotes distribuídos.

---

## Estrutura Sugerida do Repositório

```text
teobaldotech-apps/
├── index.html                  # Portal principal (HTML5 + CSS3 + JS)
├── README.md                   # Documentação do projeto
├── apps/                       # Subpastas com os PWAs e sites hospedados
│   ├── neonav/
│   │   └── index.html
│   ├── corretor/
│   │   └── index.html
│   └── dispositivo-tech/
│       └── index.html
└── releases/                   # Pacotes instaladores e hashes de verificação
    ├── NeonAV_Secure_PRO_ULTRA_2.0.msixbundle
    ├── Corretor_Inteligente_PRO.msixbundle
    └── SHA256SUMS.txt

