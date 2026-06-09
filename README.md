# Automa-o-em-Python-
Script em Python que liga roteadores Cisco e faz backup da configuração de execução biblioteca Netmiko

import os
from datetime import datetime
from netmiko import ConnectHandler, NetmikoTimeoutException, NetmikoAuthenticationException

def fazer_backup_cisco(ip, usuario, senha, device_type='cisco_ios'):
    """
    Conecta-se a um dispositivo Cisco e salva o 'running-config' num ficheiro de texto.
    """
    # Definir o timestamp para o nome do ficheiro (Ano-Mês-Dia_Hora-Minuto-Segundo)
    timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
    nome_ficheiro = f"backup_{ip}_{timestamp}.txt"
    
    # Dicionário com as informações do dispositivo
    dispositivo = {
        'device_type': device_type,  # Pode ser 'cisco_ios', 'cisco_xr', 'juniper', 'hp', etc.
        'host': ip,
        'username': usuario,
        'password': senha,
        'port': 22,                 # Porta SSH padrão
        'timeout': 10,              # Tempo limite para conexão
        'session_timeout': 60       # Tempo limite para a sessão ativa
    }

    print(f"[+] A tentar conectar a {ip}...")

    try:
        # Estabelece a conexão SSH usando o Netmiko
        net_connect = ConnectHandler(**dispositivo)

        print(f"[+] Conectado com sucesso! A obter a configuração...")

        # Envia o comando para ver a configuração em execução (running-config)
        # O strip_prompt() remove o prompt final (ex: Router#)
        # O strip_command() remove o próprio comando 'show running-config' do output
        output_config = net_connect.send_command('show running-config', read_timeout=30)
        
        output_config = net_connect.send_command('show running-config')
        
        # Cria o diretório 'backups' se ele não existir
        if not os.path.exists('backups'):
            os.makedirs('backups')

        caminho_completo = os.path.join('backups', nome_ficheiro)

        # Escreve a configuração no ficheiro
        with open(caminho_completo, 'w') as ficheiro:
            ficheiro.write(output_config)
        
        print(f"[+] SUCESSO! Backup salvo em: {caminho_completo}")
        print(f"[+] Tamanho do ficheiro: {len(output_config)} bytes")

        # Termina a sessão SSH de forma limpa
        net_connect.disconnect()

    except NetmikoTimeoutException:
        print(f"[-] ERRO: Timeout ao tentar conectar a {ip}. Verifique o IP e conectividade.")
    
    except NetmikoAuthenticationException:
        print(f"[-] ERRO: Falha de autenticação em {ip}. Verifique usuário/senha.")
    
    except Exception as e:
        print(f"[-] ERRO: Ocorreu um erro inesperado: {str(e)}")

# --- Área de Execução (Exemplo de uso) ---
if __name__ == "__main__":
    # NOTA: Em produção, use variáveis de ambiente ou um ficheiro config separado para senhas!
    IP_DO_ROTEADOR = "192.168.1.1"
    USUARIO = "admin"
    SENHA = "sua_senha_aqui"
    
    fazer_backup_cisco(IP_DO_ROTEADOR, USUARIO, SENHA)
