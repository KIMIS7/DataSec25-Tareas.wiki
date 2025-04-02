# **Bitácora seguridad de datos**
Elaborado por Salvador Iram Salas Baez
# **Parcial 1**
## **13 de Enero del 2025**
Presentación de clase y plan educativo de la materia.
## **18 de Enero del 2025**

* **CIA**:
  * **Confidencialidad**: Garantiza que la información solo sea accesible para las personas autorizadas.
  * **Integridad**: Asegura que los datos no sean alterados o manipulados de manera no autorizada.
  * **Disponibilidad**: Garantiza que la información y los sistemas estén disponibles para los usuarios autorizados cuando los necesiten.

![](https://www.f5.com/content/dam/f5-labs-v2/article/articles/edu/20190709_what_is_the_cia_triad/cia_triad.png)

* **Usability Triangle**:
  * **Seguridad**: Proteger los activos de amenazas y vulnerabilidades.
  * **Usabilidad**: Diseñar interfaces fáciles de usar y accesibles.
  * **Funcionalidad**: Cumplir con los requisitos y capacidades técnicas.
El desafío está en equilibrar estas áreas, ya que aumentar la seguridad a menudo puede reducir la usabilidad o la funcionalidad, y viceversa.

![](https://cdn.getmidnight.com/d0f1c52a0107bd8707444bbf130a0234/2022/08/functionality-usability-security.webp)

* **Riesgo**:
  * Es la probabilidad de que una amenaza aproveche una vulnerabilidad, causando un impacto negativo en los sistemas o datos.
    Fórmula básica: Riesgo = Amenaza × Vulnerabilidad × Impacto Riesgo=Amenaza×Vulnerabilidad×Impacto Se gestiona evaluando y priorizando posibles riesgos para mitigarlos.

* **MFA (Autenticación Multifactor)**:
  * Es un mecanismo de seguridad que requiere que los usuarios proporcionen al menos dos factores de autenticación de diferentes categorías:
  * Algo que sabes: Contraseña o PIN.
  * Algo que tienes: Tarjeta inteligente, token o dispositivo móvil.
  * Algo que eres: Huella digital, reconocimiento facial o escaneo de retina. MFA reduce significativamente la posibilidad de accesos no autorizados.

* **Vulnerabilidad**:
  * Es una debilidad o defecto en un sistema, software o proceso que puede ser explotado por una amenaza para comprometer la seguridad. Ejemplos:
  * Errores de configuración.
  * Software no actualizado.
  * Contraseñas débiles.

* **Amenaza**:
  * Es cualquier evento o acción potencial que podría explotar una vulnerabilidad, causando daño a los sistemas o datos. Tipos comunes:
  * **Naturales**: Terremotos, inundaciones.
  * **Humanas**: Ciberataques, errores humanos.
  * **Tecnológicas**: Fallas en hardware o software.

* **Impacto**:
  * Se refiere al efecto que tendría la explotación de una vulnerabilidad sobre los activos de una organización. Puede ser:
  * **Financiero**: Pérdidas económicas.
  * **Operativo**: Interrupciones del servicio.
  * **Reputacional**: Daño a la confianza de los clientes o socios.
El impacto es un factor clave en la evaluación de riesgos.



## **22 de Enero del 2025**
Instalación de ParrotSec en una máquina virtual.

![Parrot OS](https://github.com/user-attachments/assets/e62cbe9a-62bf-47bd-926d-12a23c3ecec3)

# Parcial 2

## **24 de Febrero del 2025**

Aplicación (@, URL, URI)
Transporte (PORTS)
TCP Y UDP
Puertos
80 http
22 ssh
21 ftp
23 telnet
25 smtp
53 dns
3306 mysql
8080 tomcat

Red (IP)
Enlace de datos (MAC)
Física (NIC)

**Investigar que son los puertos efímeros y el problema de cuando se agotan**

**Puerto efímero**
Es un puerto de protocolo de transporte de corta duración para comunicaciones de Protocolo de internet (IP). Los puertos efímeros se asignan automáticamente desde un rango predefinido en la familia de protocolos de internet.

**Problema de cuando se agotan**
Cuando se agotan los puertos efímeros, es decir, cuando se han utilizado todos los puertos disponibles para realizar conexiones, cualquier intento nuevo de establecer una conexión producirá un error.


netstat -a -n -p TCP
Lista de puertos que escuchan locamente


utilizar nmap(escaneo a toda una red) o netcat(escaneo a un solo host) para escuchar puertos de una pc remota

nmap ip

nmap -pN ip

nmap -p- ip

nmap -sV ip

nslookup url

triple handshake

montar un Metasploitable2 en maquina virtual para probar los n maps

## **26 de Febrero del 2025**

# Seguridad de Datos y Profundidad en la Protección

## 1. Seguridad de los Datos según su Estado

### En Proceso
Son datos que están en la memoria RAM y deben ser protegidos contra ataques y accesos no autorizados.

### En Reposo
Datos almacenados en:
- Bases de Datos (BD)
- Discos Duros
- Nube
- On-Premise (servidores locales)

Para protegerlos se pueden utilizar técnicas de encriptación como:
- **Cifrado**
- **Encoding**
- **Hashing**

## 2. Hashing
- Es irreversible
- Tiene una longitud fija
- Se usa para verificar la integridad de los datos

### Algoritmos de Hashing
- **Checksum + MD5** (obsoleto para seguridad, pero útil en verificación de integridad)
- **SHA-256 / SHA-512** (usados en seguridad y blockchain)
- **Salting** (añadir una cadena aleatoria a una contraseña antes de hashearla para mayor seguridad)

## 3. Datos Sensibles a Proteger
- **PII** (Personal Identifiable Information - Información de Identificación Personal)
- **Información de tarjetas de crédito**

## 4. Regulaciones de Protección de Datos
- **GDPR**: Protege datos de ciudadanos europeos
- **HIPAA**: Regula datos de salud en EE.UU.
- **SOX**: Protege datos financieros en EE.UU.
- **PCI-DSS**: Seguridad en transacciones de tarjetas de crédito (Visa, Mastercard, Amex, Discover)
- **LFPDP**: Protección de datos en México

## 5. Métodos de Protección Adicionales
- **Permisos de acceso**
- **IAM (Identity and Access Management)**
  - AWS IAM
  - Azure IAM
  - Google Cloud IAM
- **Modelo de responsabilidad compartida**
- **Principio de mínimo privilegio (Least Privilege)**

## 6. Encoding
Transforma la información en otro formato, como:
- Binario
- Octal
- Hexadecimal
- Base64
- ASCII
- Decimal

## 7. Cifrado
### Cifrado Simétrico
Todos los participantes usan la misma llave para cifrar y descifrar.
- **AES (Advanced Encryption Standard)** – usado en seguridad informática y comunicaciones seguras.
- **DES (Data Encryption Standard)** – antiguo y obsoleto.
- **ChaCha20** – rápido y seguro, usado en VPNs y aplicaciones móviles.

### Cifrado Asimétrico
Usa dos llaves: una pública para cifrar y una privada para descifrar.
- **RSA** – popular en firmas digitales y protocolos de seguridad.
- **ECC (Elliptic Curve Cryptography)** – más eficiente que RSA con claves más pequeñas.
- **Diffie-Hellman** – para intercambiar claves de cifrado de forma segura.

## 8. Seguridad en Tránsito
Uso de **SSL/TLS** para proteger datos en tránsito.

### Protocolos Seguros
- **HTTPS**
- **SSH**
- **FTPS**
- **SMTPS**
- **POP3S**
- **DNSSEC**
- **LDAPS**

### Ataques Comunes
- **MITM (Man-in-the-Middle)** – Interceptación de comunicación.
- **DNS Poisoning** – Manipulación de registros DNS.
- **MAC Address Poisoning** – Suplantación de direcciones MAC.
- **SSLCheck** – Verificación de seguridad SSL/TLS.

## 12 de marzo del 2025

Como asegurar infraestructura de arquitectura de datos en la nube.

La responsabildiad de la seguridad de la red en la nube es culpa del User (seguridad fisia)

Arquitectura de 3 capas
  - Presentation (Front)
  - Business logic (Back)
  - Almacenamiento de datos

**VPC(Nube privada virtual)** espacio aisaldo en la nube de AWS que permite desplegar servicios de nube y mantenerlos aislados de otros usuario. Se basa en una sola región, no puede haber más de una VPC en una misma región o una misma VPC en diferentes regiones.

Se puede dividir la VPC en diferentes subredes las cuales deben tener conexión con la red principal

IP address outage

IP elasticas, reservadas como publicas, estas 

Elastic network interface

**Security groups**

Son los "fireworks", para detectar el flujo de datos entre los protocolos y administrarlos   

Security group statefull, no hace falta definir una ruta de salida a uno que ya está pre definido hacia un destino.
Significa que no se debe crear una regla de salida para que pueda responder por el mismo puerto que se conectó.

**Network ACLs** 

protege todos los recursos desplegados en x grupo de seguridad


**Cómo proteger un recurso**

Pasar enrutamiento, ACLs y Segurit group

**Elastic Load Balancing (ELB)**

## 19 de marzo del 2025

**Servicio de IAM**
- Usuario: es el que debe saber a quién proporciona las credenciales.
- Proveedor: se asegura que los servicios sean seguros.
- Iam permite controlar y compartir el control individual y grupal para acceder a los recursos de AWS
- Integra servicios AWS
- Usa administración de usuarios generada.
- Multifactor authentication

Se usa acciones como federal para que llame a un superior aunque los recursos sea de si mismo.

¿Qué provee?
- Authentificación
- Autorización

Terminologias
- 

**Endpoints**
- conectar con url
- kits de desarrollos para usar 

ASegura el acceso a los datos. Administración de usuarios, grupos y supervizarlos.

**Roles de IAM**
- Caracteristicas 
  - proveer credenciales de seguridad temporales
  - los roles no son asociados a una persona unica
  - las personas, aplicaciones o servicios AWS pueden asumir un rol
  - los roles es obtenido cuando se le de el acceso
  - los token tienen credenciales volatiles

- Common use cases
  - Amazon EC2
  - Cross-account accedida por el usuario de IAM
  - APlicaicones movil

**Qué es el Hardening**
consiste en el endurecimiento del sistema, con el fin de reducir y evitar las amenazas y los peligros de este

**Logica de las politicas de IAM**

**Amazon Cognito**

## 30 de marzo del 2025

![aws-academy-graduate-aws-academy-cloud-security-foundations](https://github.com/user-attachments/assets/9d5e16c7-2ee5-4f21-8005-79998ed83c37)

## 4 de Abril del 2025

Entrega de ECP32
**Codigo**

![image](https://github.com/user-attachments/assets/a24da1cf-fb38-4724-a947-ec10cfd3fed6)

**Receptor de informacion**

![image](https://github.com/user-attachments/assets/34551339-084b-4027-8103-c0bc28ed2b3f)

