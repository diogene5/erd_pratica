# DRD, Dicionário de Dados, Atributos, Fatos e Dimensões

**No dia a dia de uma UPA, quais são as "coisas" ou os "sujeitos" principais sobre os quais precisamos guardar informações? 
**
*paciente, atendimento, prescrição*

# Dicionário de Dados

## Quais são minhas entitades/dimensões

### Dimensão Paciente
id_paciente
paciente_nome
paciente_data_nascimento
paciente_cpf
paciente_endereco

### Dimensão Atendimento

# Relações

- Um paciente: pode ter um ou mais atendimentos
- Um paciente: pode ter uma ou mais classificações de risco
- Um atendimento: pode ter uma ou mais classificações de risco
- Um atendimento: pode ter zero, um ou múltiplos exames
- Um atendimento: pode ter zero, uma ou mais prescrições
- Um atendimento pode ter um desfecho
- Um atendimento pode ter apenas um paciente
- Um pacinete pode ser visto por muitos profissionais
- Um profissinoal pode ver muitos pacientes
- Um atendimento pode ter um ou mais diagnósticos

## Chaves estrangeiras essenciais:
- id_paciente
- id_atendimento
- id_estabelecimento


## Validações temporais: 

- data_chegada <= data_classificacao <= data_desfecho
- diagnósticos: CID-10 válidos

## Indicaores:

- indicador_retorno_24h: boolean
- indicador_retorno_72h: boolean

## Categorias analíticas:

- faixa_etaria_categoria: lactente/pré-escolar/escolar/adolescente/adulto/idoso
- turno_atendimento: (manhã/tarde/noite/madrugada)