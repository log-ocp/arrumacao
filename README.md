# Track Marine · Arrumação G1/G2

App web (celular, coletor e computador) para executar o plano de arrumação dos galpões G1/G2:
tarefas por par de pallets, conferência por bipe, diferenças de saldo, mudanças de endereço e
cadastro de material (peso, volume e foto). Uso interno CBO / OceanPact.

- `index.html`: o app inteiro (HTML + JavaScript, sem dados).
- `config.js`: endereço do Supabase e chave **pública** (publishable).

Os dados (plano, quantidades, registros e fotos) ficam no Supabase, protegidos por login e por
regras de acesso (RLS). Nenhum dado de estoque fica neste repositório.
