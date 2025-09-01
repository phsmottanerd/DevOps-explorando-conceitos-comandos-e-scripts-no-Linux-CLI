# 🚀 DevOps: Explorando Conceitos, Comandos e Scripts no Linux CLI  

Este repositório reúne os scripts e anotações práticas que desenvolvi durante o curso **DevOps: explorando conceitos, comandos e scripts no Linux CLI**, realizado pela parceria **ONE Oracle + Alura**.  

## 📖 O que aprendi neste curso:  
- Conceitos iniciais de **DevOps** e sua aplicação prática.  
- Instalação e configuração de uma **VM com Ubuntu Server**.  
- Navegação e uso de comandos básicos no **Linux CLI**.  
- Criação de **scripts Shell** para automatização de tarefas.  
- Instalação e configuração do servidor **Nginx**.  
- Monitoramento de processos e automação de execuções com **cron**.  

## 🛠️ Scripts incluídos neste repositório:  
1. **update.sh** → Atualiza pacotes do sistema.  
2. **nginx_install.sh** → Instala e configura o servidor web Nginx.  
3. **backup.sh** → Realiza backup de diretórios importantes.  
4. **monitor.sh** → Monitora processos ativos e salva logs.  

## 📂 Estrutura do repositório:  

## 🚀 Como usar os scripts:  
Clone o repositório:  
```bash
chmod +x nome_do_script.sh

---

## 📂 **Scripts (exemplos para colocar na pasta `/scripts`)**

### `update.sh`
```bash
#!/bin/bash
# Script para atualizar pacotes do sistema
echo "🔄 Atualizando pacotes do sistema..."
sudo apt update && sudo apt upgrade -y
echo "✅ Atualização concluída!"
#!/bin/bash
# Script simples para backup de diretórios
BACKUP_DIR="/home/$(whoami)/backup"
SOURCE_DIR="/etc/nginx"
DATE=$(date +%F-%H%M)

mkdir -p $BACKUP_DIR
tar -czf $BACKUP_DIR/nginx-backup-$DATE.tar.gz $SOURCE_DIR

echo "📦 Backup criado em $BACKUP_DIR/nginx-backup-$DATE.tar.gz"
#!/bin/bash
# Script para monitorar processos e salvar logs
LOG_FILE="/var/log/process-monitor.log"
DATE=$(date)

echo "📊 Monitoramento iniciado em: $DATE" >> $LOG_FILE
ps aux --sort=-%mem | head -n 10 >> $LOG_FILE
echo "✅ Top 10 processos registrados em $LOG_FILE"

