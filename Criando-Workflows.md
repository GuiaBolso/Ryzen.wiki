
# Workflow

Um workflow possui a seguinte estrutura:

* Nome
* Versão
* Input schema
* Jairão
* Uma lista de passos a serem executados.

Exemplo de workflow:

```kotlin
package br.com.ryzen.secure

import br.com.ryzen.builders.InputSchemaType
import br.com.ryzen.dsl.From
import br.com.ryzen.dsl.workflow
import br.com.ryzen.payload.ReadOnlyPayload
import br.com.ryzen.steps.Method
import com.github.salomonbrys.kotson.jsonObject

workflow {
    name = "sample:secure:workflow"
    version = 1
    description = """
        Workflow that extracts segment info for the given USER ID
    """


    inputSchema {
        "os" Is InputSchemaType.STRING
    }

    event {
        name = "prometheus.lastUTSNotEncrypted"
        url = "https://prometheus.guiabolso.in/events"
        eventName = "uts:by:userID:asMap:notEncrypted"
        eventVersion = 1
        haltingEvents("error")
        payloadTemplate {
            "userId" Is { "$.identity.userId" From "input" }
        }
        outputKeys {
            "variables" Is "$.variables"
        }
    }

    http {
        name = "lagartixa.SegmentInfo"
        url = "https://lagartixa-prod.guiabolso.in/v1/segmentInfo"
        method = Method.POST
        bodyTemplate {
            "userId" Is { "$.identity.userId" From "input" }
            "os" Is { "$.payload.os" From "input" }
            "variables" Is { "$.variables" From "prometheus.lastUTSNotEncrypted" }
        }
        headers {
            "Content-Type" Is "application/json"
        }
        outputKeys {
            "segment" Is "$.segment"
            "showBanner" Is "$.showBanner"
            "icon" Is "$.icon"
            "text" Is "$.text"
        }
    }

    script {
        name = "lallaa"
        body { p: ReadOnlyPayload ->

            val userId = p.read<Long>("input", "$.identity.userId")


            jsonObject("lalala" to "llelelel")
        }
    }

    output {
        outputTemplate {
            "$" Is { "$" From "lagartixa.SegmentInfo" }
        }
    }
}
```

**name:**
 O nome é um identificador do workflow. Por padrão representa a ação a ser tomada na plataforma, as palavras no nome de um workflow devem ser separadas por ":". Exemplo: "user:login"

**version:**
 Representa a versão do workflow.

**description:**
Descrição do workflow.

**InputSchema:**
 Mapeamento do input do workflow, com ele podemos garantir a consistência de dados que vão ser utilizados dentro do workflow. Os tipos possíveis estão descritos no enum "InputSchemaType" e são:
* STRING
* INT32
* INT64
* FLOAT32
* FLOAT64
* BOOL
* JSON

Após o input schema vem a lista de steps que executam as ações do workflow, hoje existem os seguintes steps:
* **HTTP:** Step que descreve a execução de uma chamada HTTP para algum outro sistema. Ex:
```kotlin
    http {
        name = "lagartixa.SegmentInfo"
        url = "https://lagartixa-prod.guiabolso.in/v1/segmentInfo"
        method = Method.POST
        bodyTemplate {
            "userId" Is { "$.identity.userId" From "input" }
            "os" Is { "$.payload.os" From "input" }
            "variables" Is { "$.variables" From "prometheus.lastUTSNotEncrypted" }
        }
        headers {
            "Content-Type" Is "application/json"
        }
        outputKeys {
            "segment" Is "$.segment"
            "showBanner" Is "$.showBanner"
            "icon" Is "$.icon"
            "text" Is "$.text"
        }
    }
```
 
* **EVENT:** Step que descreve a execução de um evento em algum outro sistema. Ex:
```kotlin
    event {
        name = "prometheus.lastUTSNotEncrypted"
        url = "https://prometheus.guiabolso.in/events"
        eventName = "uts:by:userID:asMap:notEncrypted"
        eventVersion = 1
        payloadTemplate {
            "userId" Is { "$.identity.userId" From "input" }
        }
        outputKeys {
            "variables" Is "$.variables"
        }
    }
```

* **SCRIPT:** Step que permite a execução de um bloco de código Kotlin dentro do workflow. Ex:
```kotlin
    script {
        name = "lallaa"
        body { p: ReadOnlyPayload ->

            val userId = p.read<Long>("input", "$.identity.userId")


            jsonObject("lalala" to "llelelel")
        }
    }
```
O Step de script recebe como paramêtro de entrada um **ReadOnlyPayload** que dá acesso as todos os dados gerados no workflow até a execução do step. E deve devolver um JsonElement.

* **OUTPUT:** Deve ser o último step de todos workflows. Nele é criado o json de saída que será entregue ao client. Ex:

```kotlin
    output {
        outputTemplate {
            "someValue" Is { "$.value" From "some.Step" }
            "someOtherValue" Is { 42 }
        }
    }
```
Nesse exemplo o JSON gerado será:
```javascript
{
  "someValue": "Some value extracted from 'some.Step'",
  "someOtherValue": 42
}
```




