> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/configurations.html

Essas constantes são definidas pelo Inphinit framework

Nome                | Descrição
---                 | ---
`INPHINIT_ROOT`     | Contém o caminho real de onde esta localizado o seu projeto
`INPHINIT_PATH`     | Contém o caminho real de onde esta localizado a pasta `./system` do seu projeto
`INPHINIT_COMPOSER` | Defina como `true` para usar o `autoloader-composer`, caso contrário irá usar o `inphinit-autoload`. O padrão é `false`
`INPHINIT_URL`      | Contém o caminho HTTP de onde seu projeto está localizado
`REQUEST_TIME`      | É equivalente ao `time()`, é usada para algumas verificações, como Cache e arquivos temporários
`EOL`               | Constante para quebra de linha equivalente ao `chr(10)`, não tem um uso especial, é usada apenas para facilitar
`INPHINIT_START`    | Tempo em microssegundos de quando a aplicação foi iniciada
