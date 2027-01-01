# L2J Unity

![Java](https://img.shields.io/badge/Java-25-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Core](https://img.shields.io/badge/Core-aCis%20382-red?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Ant](https://img.shields.io/badge/Build-Apache%20Ant-A81C7D?style=for-the-badge&logo=apache&logoColor=white)

Servidor privado completo com painel gráfico L2J Unity, Login Server, Game Server e patch oficial para o cliente.

## 📦 Downloads

| Pacote | Conteúdo | Download direto |
|---|---|---|
| **L2J Unity — Revisão** | Painel, servidor, bibliotecas e SQL | [Baixar Revisão](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/RevisaoL2JUNITY.zip) |
| **Patch L2J Unity** | Arquivos oficiais do patch para o cliente | [Baixar Patch](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/Patch-L2JUnity-V1.zip) |
| **Navicat** | Ferramenta opcional para gerenciar o MySQL | [Baixar Navicat](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/navicate.rar) |
| **MySQL 5.5.21 — Windows** | Banco de dados recomendado | [Baixar MySQL](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/mysql-5.5.21-winx64.zip) |
| **WinRAR — 64 bits** | Descompactador para `.rar` e `.zip` | [Baixar WinRAR](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/winrar-x64-601br.exe) |
| **Eclipse Temurin JDK 25 — Windows** | Java 25 necessário para o painel, Login Server e Game Server | [Baixar JDK 25](https://adoptium.net/temurin/releases/?version=25&os=windows&architecture=x64&package=jdk) |
| **L2.FileEdit** | Editor de arquivos `.txt`, `.xml`, `.ini`, configurações e arquivos do servidor | [Baixar L2.FileEdit](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/L2.FileEdit.rar) |
| **Tutorial de VPS para administradores** | Configurar DDNS, portas/firewall e acesso dos jogadores | [Baixar tutorial](https://github.com/ALN2025/Projeto_L2Junity/releases/download/l2junity/TUTORIAL-VPS-ACESSO-PLAYERS.txt) |

Você também pode abrir a [página completa da release](https://github.com/ALN2025/Projeto_L2Junity/releases/latest) e baixar qualquer arquivo manualmente em **Assets**.

> **Atenção:** os links diretos dependem da publicação dos nomes exatos dos arquivos nesta release. Se um link não abrir, use a página da release acima.

## 🚀 Instalação rápida no Windows

1. Instale o Java 25 pelo link acima.
2. Instale o WinRAR pelo link acima para descompactar os arquivos `.rar` e `.zip`.
3. Extraia `RevisaoL2JUNITY.zip` em uma pasta sem caracteres especiais.
4. Extraia `navicate.rar` caso queira utilizar o Navicat para administrar o banco.
5. Extraia `L2.FileEdit.rar` para editar configurações, arquivos XML e textos do servidor.
6. Abra `RevisaoL2JUNITY\java.home.cfg`.
7. Configure os caminhos:

```ini
panel=C:/Program Files/Eclipse Adoptium/jdk-25.0.5.10002-hotspot
server=C:/Program Files/Eclipse Adoptium/jdk-25.0.5.10002-hotspot
```

8. Abra `RevisaoL2JUNITY\start_unity.exe`.
9. Clique em **LOGIN** e depois em **GAME**.

## ▶️ Ligação pelo `.bat`

Antes de iniciar, confira o caminho do Java em `RevisaoL2JUNITY\java.home.cfg`.

Execute nesta ordem:

```bat
RevisaoL2JUNITY\loginserver\startLoginServer.bat
RevisaoL2JUNITY\gameserver\startGameServer.bat
```

Ordem obrigatória:

```text
Banco de Dados → Login Server → Game Server
```

## 🖥️ Instalação em VPS Linux

1. Instale Java 25.
2. Confirme a instalação:

```bash
java -version
```

3. Configure o `JAVA_HOME`:

```bash
export JAVA_HOME=/opt/java/jdk-25
export PATH="$JAVA_HOME/bin:$PATH"
```

4. Libere as portas:

```text
2106/TCP — Login Server
7777/TCP — Game Server
```

5. Inicie nesta ordem:

```bash
cd /pasta-do-servidor/loginserver
./startLoginServer.sh

cd /pasta-do-servidor/gameserver
./startGameServer.sh
```

Na VPS, utilize os scripts `.sh`. O `start_unity.exe` e o painel gráfico são destinados ao Windows.

## 🔧 Estrutura

```text
RevisaoL2JUNITY/
├── start_unity.exe       # Painel de administração Windows
├── java.home.cfg         # Caminho do Java 25
├── loginserver/          # Servidor de autenticação
├── gameserver/           # Servidor de jogo
├── libs/                 # Bibliotecas e JAR principal
├── sql/                  # Estrutura do banco de dados
└── COMO-LIGAR-SERVIDOR.txt

patch L2junity V1/        # Patch oficial do cliente
core/                     # Código-fonte e ferramentas de compilação
```

## 🛠️ Compilação

Com o JDK 25 configurado:

```bat
core\tools\apache-ant-1.10.15\bin\ant.bat clean-classes jar
```

## ⚠️ Solução rápida de problemas

- **Java não encontrado:** confira `panel=` e `server=` em `java.home.cfg`.
- **Versão incompatível:** instale Java 25 e confirme com `java -version`.
- **Login não abre:** confirme MySQL ativo e porta `2106` liberada.
- **Game não abre:** confirme o Login ativo e porta `7777` liberada.
- **Não aparece no painel:** confira banco de dados, `hexid.txt`, firewall e configuração do IP.

## 📚 Documentação adicional

Consulte também:

- `TUTORIAL-VPS-ACESSO-PLAYERS.txt` — configuração de VPS Windows, DDNS,
  firewall, cliente e diagnóstico de conexão dos jogadores.
- `COMO-LIGAR-SERVIDOR.txt`
---

<div align="center">

**L2J Unity — aCis 382**

Desenvolvido por **@Dev ⩿ A.L.N/⪀**

</div>
