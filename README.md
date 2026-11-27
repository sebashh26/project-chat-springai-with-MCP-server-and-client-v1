# 🔌 MCP: Model Context Protocol con Spring AI

**MCP** significa *Model Context Protocol* (Protocolo de Contexto de Modelo). Es una **forma estándar de darle contexto a un modelo de IA**, conectando aplicaciones, herramientas y datos externos: una base de datos, archivos, un calendario o cualquier servicio.

## 📑 Tabla de contenido

1. [El problema](#-el-problema)
2. [Cómo se hacía antes](#-cómo-se-hacía-antes)
3. [Qué cambia con MCP](#-qué-cambia-con-mcp)
4. [Las piezas de MCP](#-las-piezas-de-mcp)
5. [Cómo funciona paso a paso](#-cómo-funciona-paso-a-paso)
6. [Más ejemplos reales](#-más-ejemplos-reales)
7. [MCP vs RAG](#-mcp-vs-rag)
8. [Tecnologías usadas](#️-tecnologías-usadas)
9. [Ejemplo en Spring AI](#-ejemplo-en-spring-ai)
10. [Configuración de Ollama](#-configuración-de-ollama)
11. [Solución de problemas](#-solución-de-problemas)
12. [Seguridad](#️-seguridad)
13. [Documentación](#-documentación)

---

## ❓ El problema

Le escribes a una IA:

> *"¿Cuál es la tasa del Crédito de Consumo hoy?"*

Por sí sola **no puede saberlo**. Solo conversa con lo que aprendió en su entrenamiento, y no puede abrir tu base de datos, ni una web, ni un archivo. Para que lo sepa, alguien tiene que **darle una forma de consultar**.

## 🕰️ Cómo se hacía antes

Cada programador conectaba la IA **a mano**. En el proyecto RAG se hizo exactamente eso: se escribió código que busca en pgvector y le pasa el texto al modelo.

Funciona, pero **solo dentro de esa aplicación**. Si mañana quieres usar la misma búsqueda desde otro chat, otro editor u otra app, hay que reescribir la conexión.

## 💡 Qué cambia con MCP

Alguien construye **una sola vez** un **servidor MCP** con las acciones disponibles. Por ejemplo, uno para un banco que ofrece dos herramientas:

- `consultar_tasa(tipo_de_credito)`
- `buscar_en_documentos(pregunta)`

Cualquier aplicación que hable MCP (un chat, un editor de código, tu propia app) puede conectarse a ese servidor y usarlas, **sin programar la conexión de nuevo**.

> 🔌 **Analogía:** MCP es como el **USB-C** de la IA. Un solo tipo de enchufe: si una herramienta habla MCP, cualquier IA compatible puede usarla.

---

## 🧩 Las piezas de MCP

| Pieza | Qué es |
| --- | --- |
| 🖥️ **Servidor MCP** | El programa que **ofrece** las herramientas (por ejemplo, una que consulta tu base de datos) |
| 📱 **Cliente MCP** | La aplicación que usa la IA (un chat, un editor, tu app Spring) y se conecta a los servidores |
| 🤖 **La IA (modelo)** | **Decide** cuándo usar cada herramienta, según lo que le pidas |

### Qué ofrece un servidor MCP

- 🛠️ **Herramientas (tools):** acciones que la IA puede pedir ejecutar.
- 📚 **Recursos (resources):** datos que puede leer, como archivos.
- 📝 **Prompts:** plantillas de instrucciones listas para usar.

---

## 🔄 Cómo funciona paso a paso

Usuario: *"¿Cuál es la tasa del Crédito de Consumo?"*

1. 📋 La aplicación le muestra a la IA la **lista de herramientas** disponibles, con una descripción de cada una.
2. 🧠 La IA lee la pregunta y decide: *"Para esto me sirve `consultar_tasa`"*.
3. 🙋 La IA **pide** usarla con el dato `tipo = consumo`. La IA no la ejecuta ella misma.
4. ⚙️ La aplicación llama al servidor MCP, que consulta la base y devuelve `15,5%`.
5. 💬 La IA recibe ese dato y responde: *"La tasa es 15,5% anual."*

La respuesta sale de **datos reales**, no de una suposición del modelo.

---

## 🌍 Más ejemplos reales

| Servidor MCP | Qué le puedes pedir a la IA |
| --- | --- |
| 📁 **Archivos** | *"Busca dónde uso `StringUtils` y dime qué archivos hay que cambiar"* |
| 🐙 **GitHub** | *"Resume los últimos 5 commits y dime cuáles tocan el README"* |
| 📅 **Calendario** | *"Agéndame una reunión el viernes a las 10"* |
| 🐘 **Base de datos** | *"¿Cuántos fragmentos hay guardados en `vector_store`?"* |

---

## ⚖️ MCP vs RAG

| | RAG | MCP |
| --- | --- | --- |
| **Qué le das a la IA** | **Texto** para que lea antes de responder | **Acciones** que puede pedir: consultar, buscar, crear, borrar |
| **Cómo funciona** | Se busca información similar y se agrega al prompt | La IA decide llamar a una herramienta y recibe el resultado |
| **Alcance** | Normalmente dentro de una aplicación | Reutilizable desde cualquier cliente compatible |

Se pueden **combinar**: la búsqueda en pgvector del proyecto RAG podría ser una herramienta MCP más.

---

## 🛠️ Tecnologías usadas

| Tecnología | Para qué se usa |
| --- | --- |
| ☕ **Java** | Lenguaje del proyecto |
| 🍃 **Spring Boot 4** | Framework de la aplicación |
| 🧩 **Spring AI 2.x** | Integración con modelos de IA, `ChatClient` y soporte de MCP |
| 🔌 **MCP (Model Context Protocol)** | Estándar para conectar la IA con herramientas y datos |
| 🖥️ **Spring AI MCP Server** | Expone tus herramientas como servidor MCP (`spring-ai-starter-mcp-server-webmvc`) |
| 📱 **Spring AI MCP Client** | Conecta tu app a servidores MCP (`spring-ai-starter-mcp-client`) |
| 🏷️ **`@Tool`** | Anotación que convierte un método Java en una herramienta para la IA |
| 🦙 **Ollama** | Ejecuta los modelos de IA en local |
| 📦 **Maven** | Gestión de dependencias |
| 💻 **IntelliJ IDEA** | IDE de desarrollo |
| 🌿 **Git** | Control de versiones |

---

## 🧪 Ejemplo en Spring AI

### 🖥️ Lado servidor: crear una herramienta

Una herramienta es un método Java con una **descripción**, que es lo que la IA lee para decidir cuándo usarlo:

```java
@Component
public class TasaTools {

    @Tool(description = "Devuelve la tasa anual de un tipo de crédito del banco")
    public String tasaCredito(String tipo) {
        // aquí consultas tu base de datos
        return "15,5% anual";
    }
}
```

Y se publica como herramienta del servidor MCP con un `ToolCallbackProvider`:

```java
@Bean
ToolCallbackProvider bancoTools(TasaTools tasaTools) {
    return MethodToolCallbackProvider.builder()
            .toolObjects(tasaTools)
            .build();
}
```

Dependencia del servidor (usa `webflux` en lugar de `webmvc` si tu proyecto es reactivo):

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

> ℹ️ El nombre exacto de la dependencia y la propiedad del protocolo de transporte pueden variar según tu versión de Spring AI. Confírmalos en la documentación.

### 📱 Lado cliente: usar las herramientas con el `ChatClient`

Dependencia del cliente:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

Inyecta el proveedor de herramientas MCP y pásalo al `ChatClient`:

```java
@Bean
ChatClient chatClient(ChatClient.Builder builder, SyncMcpToolCallbackProvider provider) {
    return builder.defaultTools(provider).build();
}
```

La conexión al servidor MCP se configura en el `application.properties` del cliente (revisa la documentación para las propiedades de tu tipo de conexión).

### ⚠️ `defaultToolCallbacks` está deprecado

En Spring AI 2.0, el método `defaultToolCallbacks(...)` está deprecado y se eliminará en la versión 3.0.0. Su reemplazo es `defaultTools(...)`:

```java
// ❌ Deprecado
builder.defaultToolCallbacks(provider.getToolCallbacks()).build();

// ✅ Ahora
builder.defaultTools(provider).build();
```

`defaultTools` acepta objetos con métodos `@Tool`, instancias de `ToolCallback`, instancias de `ToolCallbackProvider` y arreglos o colecciones de ellos.

Para usar las herramientas solo en una petición, se usa `.tools(...)` en lugar de `.toolCallbacks(...)`:

```java
chatClient.prompt()
        .user("¿Cuál es la tasa del Crédito de Consumo?")
        .tools(provider)
        .call()
        .content();
```

---

## 🦙 Configuración de Ollama

El cliente MCP necesita un **modelo de chat que soporte tools**. Define el modelo en el `application.properties` de **cada proyecto**:

```properties
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=llama3.2:3b
```

- En `ollama.com/library`, cada modelo muestra la etiqueta **`tools`** si puede llamar herramientas.
- Los modelos muy pequeños (por ejemplo `qwen3:0.6b`) suelen fallar al decidir cuándo usar una herramienta o con qué argumentos. Si ignora tu servidor MCP o inventa los datos, prueba uno más grande.
- Descarga el modelo y comprueba el nombre exacto:

```bash
ollama pull llama3.2:3b
ollama list
```

---

## 🧯 Solución de problemas

### ❌ `HTTP 404 - model 'mistral' not found`

Spring AI usa `mistral` como modelo por defecto de Ollama cuando el proyecto no define ninguno, y no lo tienes descargado. Define `spring.ai.ollama.chat.options.model` en el proyecto (revisa que `model` esté bien escrito) o descarga el modelo con `ollama pull`. El nombre debe aparecer **exactamente igual** en `ollama list`.

### ⚠️ `defaultToolCallbacks(...) is deprecated since version 2.0.0 and marked for removal`

Es una advertencia, no un error. Cambia a `defaultTools(provider)`, como se muestra arriba.

### 🧪 La IA no usa mi herramienta

- Revisa que el **modelo soporte tools**.
- Escribe una descripción clara en `@Tool(description = "...")`: es lo que lee la IA para decidir.
- Haz una pregunta que **obligue** a usar la herramienta y confirma en los logs que se llamó.

### ⌨️ IntelliJ no autocompleta

- Recarga Maven: pestaña **Maven**, **Reload All Maven Projects**.
- El autocompletado de propiedades de Spring en `application.properties` lo da el plugin de Spring, que viene en **IntelliJ Ultimate**. En la edición Community no existe.
- Comprueba que el SDK del proyecto coincide con el de tu `pom.xml`.
- Prueba **File > Invalidate Caches... > Invalidate and Restart**.

---

## ⚠️ Seguridad

MCP permite que la IA **pida acciones reales**: leer, escribir, borrar. Por eso:

- Conecta solo servidores MCP **en los que confíes**.
- Da los **permisos mínimos** necesarios.
- No expongas herramientas que borren datos si no las necesitas.

---

## 📖 Documentación

- [Tool Calling (Spring AI)](https://docs.spring.io/spring-ai/reference/2.1/api/tools.html)
- [Using MCP Tools (Spring AI)](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/mcp.html)