## Ambiente

- i5 CPU 2.53 Ghz
- 8GB Ram
- Windows 8.1 64bit
- PHP 5.6
- Apache 2.4 (módulo apache2handler)

## Comparação de pico de memória

Quanto menor o valor melhor é o resultado, pois significa que consumiu menos memória do servidor

- Inphinit: 374.49 Kb
- Silex: 2426.91 Kb
- Lumen: 2595.03 Kb
- Laravel 5.2: 7869.96 Kb
- CodeIgniter 3: 1284.68 Kb
- FatFree: 990.14 Kb

![pico de memória](assets/php-framework-memory-peak.png)

## Comparação de requisições por segundo

Quanto maior o valor melhor é o resultado, pois significa que conseguiu responder mais requisições HTTP em menor tempo (rps = requisições por segundo)

- Inphinit: 587.15 rps
- Silex: 93.45 rps
- Lumen: 87.89 rps
- Laravel 5.2: 14.17 rps
- CodeIgniter 3: 141.33 rps
- FatFree: 385.82 rps

![requisições por segundo](assets/php-framework-requests-per-second.png)
