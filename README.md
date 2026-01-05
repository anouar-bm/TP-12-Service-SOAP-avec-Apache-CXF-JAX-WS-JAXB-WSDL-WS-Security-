# 🌐 Service Web SOAP avec Apache CXF

Service web SOAP développé en **Java** utilisant **Apache CXF**, **JAX-WS**, et **JAXB** pour démontrer la création et le déploiement de web services SOAP avec génération automatique de WSDL.

## 📸 Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/8ea99820-3a29-446f-b9e2-3240ef25c785" width="600" alt="WSDL Interface"/>
  <img src="https://github.com/user-attachments/assets/3deaedb3-f87a-40b5-89a9-6ca43a32c026" width="600" alt="SOAP Service"/>
</p>

## ✨ Fonctionnalités

- 👋 **SayHello** - Service de salutation simple
- 🔍 **FindPerson** - Recherche de personne par ID
- 📄 **WSDL Auto-généré** - Documentation automatique du service
- 🚀 **Serveur Jetty intégré** - Déploiement standalone
- 🔄 **Sérialisation JAXB** - Conversion automatique XML ↔ Java

## 🛠️ Stack Technique

- **Java 24** + Maven
- **Apache CXF 4.1.3** - Framework SOAP
- **JAX-WS** - API Web Services
- **JAXB** - Binding XML/Java
- **Jetty** - Serveur HTTP embarqué

## 🚀 Utilisation

```bash
# Compiler le projet
mvn clean install

# Lancer le serveur
mvn exec:java

# Accéder au WSDL
# http://localhost:8080/services/HelloService?wsdl
```
