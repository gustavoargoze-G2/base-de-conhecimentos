# Migração de dados

Responsável: Caio Souza

# Contexto:

O Cliente usa um sistema chamado cred8, que existe desde 1998, desktop com banco postgre.

Aqui deixarei documentado o processo de migração dos dados desse sistema citado acima para nossa api que usa banco mysql.

A Migração será feita utilizando exportações e importações de csv usando Dbeaver.

Algumas informações serão migradas de um dump do banco de proução do cred8 e outras vamos reutilizar da migração passada que já foi feita.

## Dump

Na aba de acessos desse projeto, tem as credenciais do banco de produção deles, puxar um dump de lá, obviamente não é bom fazer a migração de lá para o nosso banco.

## Migração de dados

Primeiro de tudo, no postgre, ativar as extensions caso não estejam ativas.

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
```

![image.png](image%2018.png)

Na hora da migração, sempre selecionar o Replace method: INSERT IGNORE.

### Grupos

Na tabela group, do banco de produção do MB, rodar a query:

```sql
SELECT id,name FROM `group` g ORDER BY id;
```

Após, inserir na tabela group

### Títulos

Na tabela title, do banco de produção do MB, rodar a query:

```sql
SELECT id,
name,
isVisitor,
separation,
swap,
recognition,
groupId FROM title t ORDER BY id;
```

Após, inserir na tabela title

### Motivos

Na tabela reason, do banco de produção do MB, rodar a query:

```sql
SELECT id, name, category from reason r ORDER BY id;
```

Após, inserir na tabela reason

Na tabela reason, fazer a insercao do registro que possuia id 0 e foi cortado na hora da migracao

```sql
INSERT INTO reason (name, category)
VALUES ('NAO INFORMADO', 'MEMBER_ACTIVATION_INACTIVATION');
```

pegar o id desse registro e no export de usuarios, troca o id zero para ele, veja abaixo

### Usuários

na tabela adm_membro, rodar a query:

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    m.id_membro as id,
    m.nome as name,
   	CASE WHEN NULLIF(TRIM(m.cpf), '') IS NULL THEN NULL ELSE UPPER(m.cpf) END as cpf,
    CASE WHEN NULLIF(TRIM(m.rg), '') IS NULL THEN NULL ELSE UPPER(m.rg) END as rg,
    'MEMBRO' as role,
    CASE WHEN m.situacao2 = 2 THEN 1 ELSE 0 END as isBlock,
    CASE WHEN m.sexo = 1 THEN 'Masculino' ELSE 'Feminino' END AS gender,
    m.dt_nasc as birthDate,
	  CASE
	    WHEN upper(unaccent(m.est_civil)) IN (
	        'SOLTEIRO', 'SOLTEIRA', 'S', 'SLT', 'SOLLTEIRO', 'SOLETEIRO', 'SOLTEIRO(A)', 'SOLTEIRAO'
	    ) THEN 'Solteiro'
	    WHEN upper(unaccent(m.est_civil)) LIKE 'CASAD%' OR upper(unaccent(m.est_civil)) LIKE 'C A S A D%' THEN 'Casado'
	    WHEN upper(unaccent(m.est_civil)) IN (
	        'DIVORCIADO', 'DIVORCIADA', 'DIVORCIAD', 'DIVORCIADO(A)', 'DIVORCIADAS'
	    ) THEN 'Divorciado'
	    ELSE 'Não Informado'
		END as civilStatus,
    m.natural_cidade as cityOfBirth,
    m.natural_uf as birthState,
    m.pais as countryOfBirth,
    CASE WHEN upper(unaccent(m.pais::text)) = 'BRASIL' THEN 'Brasileiro' ELSE 'Estrangeiro' END AS nationality,
    m.rg_dt_emissao as dateRgOfIssue,
    CASE WHEN upper(unaccent(m.inss_recolhe::text)) IN ('SIM','S','P') THEN '1' ELSE '0' END AS getInss,
    m.rg_emissor as issuingRg,
    CASE
        WHEN upper(unaccent(m.instrucao)) LIKE '%DOUTOR%' THEN 'Doutorado'
        WHEN upper(unaccent(m.instrucao)) LIKE '%MESTR%' THEN 'Mestrado'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SUPERIOR%' THEN 'Superior'
        WHEN upper(unaccent(m.instrucao)) LIKE '%FACUL%' THEN 'Superior'
        WHEN upper(unaccent(m.instrucao)) LIKE '%MEDIO%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%ENSINO MEDIO%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%FUNDAMENTAL%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%ENS FUND%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%1 GRAU%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%2 GRAU%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SERIE%' AND upper(unaccent(m.instrucao)) LIKE '%FUND%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SERIE%' AND upper(unaccent(m.instrucao)) LIKE '%MED%' THEN 'Médio'
        WHEN m.instrucao IS NULL OR TRIM(m.instrucao) = '' THEN 'Não Informado'
        WHEN upper(unaccent(m.instrucao)) IN ('NAO INFORMADO', 'NÃO INFORMADO', 'NÃO INFORMADA', 'NAO INFORMADA', 'N INFORMADO', '?', 'N/I', 'N', 'NI') THEN 'Não Informado'
        ELSE 'Não Informado'
    END AS instructionLevel,
    m.profissao as profession,
    m.pai as fatherName,
    m.mae as motherName,
    m.nm_conjuge as nameOfTheSpouse,
    m.dt_nasc_conjuge as spouseDateOfBirth,
    m.dt_casamento as weddingDate,
    1 as isActiveAccount,
    1 as firstLogin,
    m.id_membro as codeMember,
    0 as termsOfUseAccepted,
    CASE WHEN m.id_titulo = 0 THEN 36 ELSE m.id_titulo END as titleId,
    CASE WHEN m.id_motivo = 0 THEN 40 ELSE m.id_motivo END as reasonId,
    m.dt_alteracao as updateDate,
    0 as amountOfInvalidLogin,
    0 as usingSystem
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para as colunas cpf e rg marcar o transform expression e colocar

```sql
 cpf.trim() == '' ? null : cpf
 rg.trim() == '' ? null : rg
 getinss == 0 ? null : getinss
```

### Setores

No Backup, para puxar os setores que tem nomes duplicados:

```sql
SELECT *
FROM adm_setor s
WHERE EXISTS (
    SELECT 1
    FROM adm_setor s2
    WHERE unaccent(upper(s2.setor_nm)) = unaccent(upper(s.setor_nm))
      AND s2.id_setor <> s.id_setor
)
ORDER BY s.id_setor;
```

Antes eram 5 duplicados, atualmente são só 4:

Antes:

![image.png](image%2019.png)

Agora 4:

![image.png](image%2020.png)

Query para achar os 8 setores citados:

```sql
id_setor IN (204,1223,1251,1284,1702,2006,2012,2014)
```

Ficou combinado de trocar o nome deles para “NOME + Duplicado”, então esses 4 desses 8 terão o nome alterado para não perder dados na migração.

Antes:

![image.png](image%2021.png)

Agora:

![image.png](image%2022.png)

Dessa forma, os em Laranja são os que tiveram nome alterado.

Na tabela adm_setor, rodar a query:

```sql
WITH usuarios_deduplicados AS (
    WITH deduplicados AS (
        SELECT *,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
            ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
        FROM adm_membro
    )
    SELECT
        m.id_membro as id
    FROM deduplicados m
    INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
    INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
    WHERE 
          (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
      AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
      AND m.rn_code_member = 1
),
setores AS (
    SELECT DISTINCT ON (upper(unaccent(m.setor_nm::text)))
      m.id_setor AS id,
      m.id_setor AS sectorId,
      m.setor_nm AS name,
      CASE 
        WHEN m.status = 0 THEN 0 
        ELSE 1 
      END AS isActive,
      CASE 
        WHEN m.id_membro_responsavel = 0 THEN 0
        WHEN EXISTS (
            SELECT 1 FROM usuarios_deduplicados u WHERE u.id = m.id_membro_responsavel
        ) THEN m.id_membro_responsavel
        ELSE 0
      END AS leaderId,
      CASE 
        WHEN m.id_membro_presidente = 0 THEN 0
        WHEN EXISTS (
            SELECT 1 FROM usuarios_deduplicados u WHERE u.id = m.id_membro_presidente
        ) THEN m.id_membro_presidente
        ELSE 0
      END AS presidentId,
      CASE
        WHEN m.id_setor BETWEEN 1 AND 101 THEN 'Setor Grande'
        WHEN m.id_setor BETWEEN 102 AND 200 THEN 'Setor Pequeno'
        WHEN m.id_setor BETWEEN 1101 AND 2000 THEN 'Campo'
        WHEN m.id_setor BETWEEN 2001 AND 2099 THEN 'Ministério'
        WHEN m.id_setor >= 4102 THEN 'Outros'
      END AS typeSector
    FROM adm_setor m
)
SELECT * FROM setores;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para as colunas leaderid e presidentid marcar o transform expression e colocar

```sql
 leaderid == 0 ? null : leaderid
 presidentid == 0 ? null : presidentid
```

Após, inserir na tabela sector.

### Congregações

na tabela adm_congregacoes rodar a query:

```sql
WITH usuarios_deduplicados AS (
    WITH deduplicados AS (
        SELECT *,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
            ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
        FROM adm_membro
    )
    SELECT
        m.id_membro as id
    FROM deduplicados m
    INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
    INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
    WHERE 
          (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
      AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
      AND m.rn_code_member = 1
),
setores AS (
    SELECT DISTINCT ON (upper(unaccent(m.setor_nm::text)))
        m.id_setor AS sectorId
    FROM adm_setor m 
    ORDER BY upper(unaccent(m.setor_nm::text)), m.id_setor
)
SELECT 
  c.id_congregacao AS churchId,
  c.id_setor AS sectorId,
  c.congregacao_nm AS name,
  CASE 
        WHEN c.id_guarda_oferta = 0 THEN 0
        WHEN EXISTS (
            SELECT 1 FROM usuarios_deduplicados u WHERE u.id = c.id_guarda_oferta
        ) THEN c.id_guarda_oferta
        ELSE 0
  END AS guardId,
  CASE 
        WHEN c.id_secretario = 0 THEN 0
        WHEN EXISTS (
            SELECT 1 FROM usuarios_deduplicados u WHERE u.id = c.id_secretario
        ) THEN c.id_secretario
        ELSE 0
  END AS secretaryId,
  CASE 
        WHEN c.id_membro_responsavel = 0 THEN 0
        WHEN EXISTS (
            SELECT 1 FROM usuarios_deduplicados u WHERE u.id = c.id_membro_responsavel
        ) THEN c.id_membro_responsavel
        ELSE 0
      END AS leaderId,
  NULL AS phone,
  COALESCE(
    CAST(NULLIF(regexp_replace(c.capacidade, '[^0-9]', '', 'g'), '') AS integer),
    0
  ) as capacity,
  CASE
    WHEN upper(unaccent(c.imovel::text)) IN ('PROPRIO', 'PROPRIA') THEN 'OWNER'
    ELSE 'LEASED'
  END AS property,
  CASE 
    WHEN c.sta = 2 THEN 'INACTIVE'
    WHEN c.sta IN (0, 1) THEN 'ACTIVE'
    ELSE 'UNKNOWN'
  END AS status
FROM adm_congregacao c
WHERE c.id_setor IN (
    SELECT sectorId FROM setores
)
ORDER BY upper(unaccent(c.congregacao_nm::text)), c.id_congregacao;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para a coluna capacity marcar o transform expression e colocar

```sql
leaderid == 0 ? null : leaderid
guardid == 0 ? null : guardid
secretaryid == 0 ? null : secretaryid
```

Após, inserir na tabela congregations.

Ainda na tabela adm_congregacoes, rodar a query:

```sql
SELECT
  gen_random_uuid() AS id,
  c.cep AS zipCode,
  c.endereco AS address,
  c.bairro AS district,
  c.cidade AS city,
  c.uf AS state,
  c.id_congregacao AS congregationChurchId
FROM adm_congregacao c
WHERE c.id_setor IN (
  SELECT DISTINCT ON (upper(unaccent(s.setor_nm::text)))
    s.id_setor
  FROM adm_setor s
  ORDER BY upper(unaccent(s.setor_nm::text)), s.id_setor
)
ORDER BY upper(unaccent(c.congregacao_nm::text)), c.id_congregacao;
```

Após, inserir na tabela congregation_address

Ainda na tabela adm_congregacoes, rodar a query:

```sql
WITH usuarios_deduplicados AS (
    WITH deduplicados AS (
        SELECT *,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
            ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
            ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
        FROM adm_membro
    )
    SELECT
        m.id_membro as id
    FROM deduplicados m
    INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
    INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
    WHERE 
          (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
      AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
      AND m.rn_code_member = 1
),
setores AS (
    SELECT DISTINCT ON (upper(unaccent(m.setor_nm::text)))
        m.id_setor AS sectorId
    FROM adm_setor m 
    ORDER BY upper(unaccent(m.setor_nm::text)), m.id_setor
)
SELECT
  c.id_congregacao AS congregationChurchId,
  gen_random_uuid() AS id,
COALESCE((POSITION(UPPER(unaccent('Domingo')) IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS sunday,
COALESCE((POSITION(UPPER(unaccent('Segunda')) IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS monday,
COALESCE((POSITION(UPPER(unaccent('Terca'))   IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS tuesday,
COALESCE((POSITION(UPPER(unaccent('Quarta'))  IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS wednesday,
COALESCE((POSITION(UPPER(unaccent('Quinta'))  IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS thursday,
COALESCE((POSITION(UPPER(unaccent('Sexta'))   IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS friday,
COALESCE((POSITION(UPPER(unaccent('Sabado'))  IN UPPER(unaccent(c.dias_de_culto))) > 0)::int, 0) AS saturday
FROM adm_congregacao c
WHERE c.id_setor IN (
    SELECT sectorId FROM setores
)
ORDER BY upper(unaccent(c.congregacao_nm::text)), c.id_congregacao;
```

Após, inserir na tabela worship_days

### User Congregation

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as userId,
    id_setor as sectorId,
    id_congregacao as congregationChurchId,
    dt_batismo_aguas as waterBaptismDate,
    batismo_aguas_igreja as church,
    dt_batismo_e_santo as holySpiritBaptismDate,
    admitido as admittedBy,
    dt_admitido as issueDate
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Após, inserir na tabela user_congregation.

### User Contact

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as userId,
    m.cep as zipCode,
    m.endereco as address,
    m.numero as number,
    m.obs as observation,
    m.complemento as compliment,
    m.bairro as district,
    m.cidade as city,
    m.uf as state,
    m.local_cidade as referencePoint,
    m.email as email,
    m.fone_celular as contactPhone,
    m.fone as fixedPhone,
    m.fone_recado as numberForErrands
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para a coluna email e contactPhone marcar o transform expression e colocar

```sql
email.trim() == '' ? null : email
contactphone.trim() == '' ? null : contactphone
```

Após, inserir na tabela user_contact.

### User Eclesiastic

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as userId,
	  m.dt_batismo_aguas as dateBaptism,
	  m.batismo_aguas_cidade as cityBaptism,
	  m.batismo_aguas_uf as stateBaptism,
	  m.dt_batismo_e_santo as dateholySpiritBaptism,
	  m.batismo_aguas_igreja as nameChurchHolySpiritBaptismo,
	  m.dt_apresentado as dateApresentation,
	  m.apresentado_local as localApresentation,
	  m.dt_admitido as dateAdmission,
	  m.dt_consag_diacono as dateDeacon,
	  m.diacono_local_cons as localDeacon,
	  m.dt_consag_presbitero as dateElder,
	  m.presbitero_local_cons as localElder,
	  m.dt_consag_evangelista as dateEvangelist,
	  m.evangelista_convencao as localEvangelist,
	  m.dt_consag_pastor as dateShepherd,
	  m.pastor_convencao as localShepherd,
	  m.teologico as nameCouseTheologicalShepherd
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Após, inserir na tabela user_eclesiastic.

### User Register

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as userId,
	COALESCE(m.registro, 0) as register,
	COALESCE(m.id_membro_local, 0) as registerLocal,
	COALESCE(m.id_convencao_estadual, 0) as confradesp,
	COALESCE(m.id_convencao_estadual, 0) as cgadb,
    m.id_membro as code,
    CASE WHEN m.id_motivo = 0 THEN 40 ELSE m.id_motivo END as reason,
    m.dt_admitido as admissionDate,
    m.dt_alteracao as changeDate,
CASE 
    WHEN m.origem = '1' THEN 'Catolicismo'
    WHEN m.origem = '2' THEN 'Lar evangélico'
    WHEN m.origem = '3' THEN 'Espiritismo'
    WHEN m.origem = '4' THEN 'Outros credos'
    ELSE 'Não informado'
END AS origin
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para as colunas *register, registerLocal, confradesp e cgadb* marcar o transform expression e colocar

```sql
register == 0 ? null : register
registerlocal == 0 ? null : registerlocal
confradesp == 0 ? null : confradesp
cgadb == 0 ? null : cgadb
```

Após, inserir na tabela user_registers.

### User Finance

Na tabela adm_membro_financeiro rodar a query:

```sql
SELECT
    gen_random_uuid() AS id,
    m.id_membro as userId,
    m.data_quitacao as dateFinance,
    m.valor_original as value,
    m.valor_pago as balance
FROM adm_membro_financeiro m
WHERE 
     quitado = 1
ORDER BY m.id_membro;
```

Após, inserir na tabela user_finance.

### User History

Na tabela adm_historico rodar a query:

```sql
SELECT
    ah.id_historico AS id,
    ah.id_membro AS userId,
    ah.descricao AS description,
    ah.dt_historico AS date,
    at.titulo_nm AS title
FROM adm_historico ah
LEFT JOIN adm_titulos at ON ah.id_titulo = at.id_titulo
where ah.id_membro != 0
ORDER BY ah.id_membro;
```

Após, inserir na tabela user_history.

### Positions Groups

Na tabela adm_funcao_grupo rodar a query:

```sql
SELECT
    CASE 
        WHEN afg.id_funcao_grupo = 0 THEN 127
        ELSE afg.id_funcao_grupo
    END as id,
    afg.nm_funcao_grupo as name
FROM adm_funcao_grupo afg
ORDER BY 
    CASE 
        WHEN afg.id_funcao_grupo = 0 THEN 127
        ELSE afg.id_funcao_grupo
    END;
```

Após, inserir na tabela positions_groups.

### Positions

Na tabela adm_funcao rodar a query:

```sql
SELECT
    CASE 
        WHEN af.id_funcao_grupo = 0 THEN 127
        ELSE af.id_funcao_grupo
    END as positionsGroupId,
    af.id_funcao as id,
    af.nm_funcao as name
FROM adm_funcao af 
ORDER BY 
    CASE 
        WHEN af.id_funcao_grupo = 0 THEN 127
        ELSE af.id_funcao_grupo
    END;
```

Após, inserir na tabela positions.

### Sed Congregation

Na tabela adm_setor_sede rodar a query:

```sql
select 
	gen_random_uuid() AS id,
    ass.id_congregacao_sede as congregationChurchId,
    ass.id_setor as sectorId
FROM adm_setor_sede ass
ORDER BY ass.id_setor;
```

Após, inserir na tabela sed congregation.

### Permission

Na tabela permission do mb de prod rodar a query:

```sql
SELECT id,name from permission p;
```

Após, inserir na tabela permission.

### Role

Na tabela role do mb de prod rodar a query:

```sql
SELECT id, name from role;
```

Após, inserir na tabela role.

### Permission Role

Na tabela permission_role do mb de prod rodar a query:

```sql
SELECT id, roleId, permissionId from permission_role pr;
```

Após, inserir na tabela permission_role.

### Role Access Level

Na tabela role_access_level do mb de prod rodar a query:

```sql
SELECT  id,`level`, roleId, permissionId from role_access_level ral ;
```

Após, inserir na tabela role_access_level.

## Após rodar a migration

- Rodar o seeder.
- Inserir um registro na tabela contact manualmente, com as informações das redes sociais e dados de contato.

### Cidades, Estados e Paises

Acessar essa lista de [dumps.sql](https://drive.google.com/drive/folders/1OhaDbmvtKXQ8c9dNJ2b65TwQERgZyrmb?usp=drive_link)

Baixar eles e inserir na base de dados com TOOLS → Restore Database

### Cred 8 Member

na tabela adm_membro, rodar a query:

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    m.id_membro as id,
    m.nome as name,
   	CASE WHEN NULLIF(TRIM(m.cpf), '') IS NULL THEN NULL ELSE UPPER(m.cpf) END as cpf,
    CASE WHEN NULLIF(TRIM(m.rg), '') IS NULL THEN NULL ELSE UPPER(m.rg) END as rg,
    CASE WHEN m.situacao2 = 2 THEN 1 ELSE 0 END as isBlock,
    CASE WHEN m.sexo = 1 THEN 'Masculino' ELSE 'Feminino' END AS gender,
    m.dt_nasc as birthDate,
	  CASE
	    WHEN upper(unaccent(m.est_civil)) IN (
	        'SOLTEIRO', 'SOLTEIRA', 'S', 'SLT', 'SOLLTEIRO', 'SOLETEIRO', 'SOLTEIRO(A)', 'SOLTEIRAO'
	    ) THEN 'Solteiro'
	    WHEN upper(unaccent(m.est_civil)) LIKE 'CASAD%' OR upper(unaccent(m.est_civil)) LIKE 'C A S A D%' THEN 'Casado'
	    WHEN upper(unaccent(m.est_civil)) IN (
	        'DIVORCIADO', 'DIVORCIADA', 'DIVORCIAD', 'DIVORCIADO(A)', 'DIVORCIADAS'
	    ) THEN 'Divorciado'
	    ELSE 'Não Informado'
		END as civilStatus,
    m.natural_cidade as cityOfBirth,
    m.natural_uf as birthState,
    m.pais as countryOfBirth,
    CASE WHEN upper(unaccent(m.pais::text)) = 'BRASIL' THEN 'Brasileiro' ELSE 'Estrangeiro' END AS nationality,
    m.rg_dt_emissao as dateRgOfIssue,
    CASE WHEN upper(unaccent(m.inss_recolhe::text)) IN ('SIM','S','P') THEN '1' ELSE '0' END AS getInss,
    m.rg_emissor as issuingRg,
    CASE
        WHEN upper(unaccent(m.instrucao)) LIKE '%DOUTOR%' THEN 'Doutorado'
        WHEN upper(unaccent(m.instrucao)) LIKE '%MESTR%' THEN 'Mestrado'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SUPERIOR%' THEN 'Superior'
        WHEN upper(unaccent(m.instrucao)) LIKE '%FACUL%' THEN 'Superior'
        WHEN upper(unaccent(m.instrucao)) LIKE '%MEDIO%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%ENSINO MEDIO%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%FUNDAMENTAL%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%ENS FUND%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%1 GRAU%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%2 GRAU%' THEN 'Médio'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SERIE%' AND upper(unaccent(m.instrucao)) LIKE '%FUND%' THEN 'Fundamental'
        WHEN upper(unaccent(m.instrucao)) LIKE '%SERIE%' AND upper(unaccent(m.instrucao)) LIKE '%MED%' THEN 'Médio'
        WHEN m.instrucao IS NULL OR TRIM(m.instrucao) = '' THEN 'Não Informado'
        WHEN upper(unaccent(m.instrucao)) IN ('NAO INFORMADO', 'NÃO INFORMADO', 'NÃO INFORMADA', 'NAO INFORMADA', 'N INFORMADO', '?', 'N/I', 'N', 'NI') THEN 'Não Informado'
        ELSE 'Não Informado'
    END AS instructionLevel,
    m.profissao as profession,
    m.pai as fatherName,
    m.mae as motherName,
    m.nm_conjuge as nameOfTheSpouse,
    m.dt_nasc_conjuge as spouseDateOfBirth,
    m.dt_casamento as weddingDate,
    m.id_membro as codeMember
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para as colunas cpf e rg marcar o transform expression e colocar

```sql
 cpf.trim() == '' ? null : cpf
 rg.trim() == '' ? null : rg
 getinss == 0 ? null : getinss
```

### Cred8 Member Congregation

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as cred8MemberId,
    id_setor as sectorId,
    id_congregacao as congregationChurchId,
    dt_batismo_aguas as waterBaptismDate,
    batismo_aguas_igreja as church,
    dt_batismo_e_santo as holySpiritBaptismDate,
    admitido as admittedBy,
    dt_admitido as issueDate
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Após, inserir na tabela cred8_member_congregation.

### Cred 8 Member Contact

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as cred8MemberId,
    m.cep as zipCode,
    m.endereco as address,
    m.numero as number,
    m.obs as observation,
    m.complemento as compliment,
    m.bairro as district,
    m.cidade as city,
    m.uf as state,
    m.local_cidade as referencePoint,
    m.email as email,
    m.fone_celular as contactPhone,
    m.fone as fixedPhone,
    m.fone_recado as numberForErrands
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para a coluna email e contactPhone marcar o transform expression e colocar

```sql
 email.trim() == '' ? null : email
 contactphone.trim() == '' ? null : contactphone
```

### Cred 8 Member Eclesiastic

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as cred8MemberId,
	  m.dt_batismo_aguas as dateBaptism,
	  m.batismo_aguas_cidade as cityBaptism,
	  m.batismo_aguas_uf as stateBaptism,
	  m.dt_batismo_e_santo as dateholySpiritBaptism,
	  m.batismo_aguas_igreja as nameChurchHolySpiritBaptismo,
	  m.dt_apresentado as dateApresentation,
	  m.apresentado_local as localApresentation,
	  m.dt_admitido as dateAdmission,
	  m.dt_consag_diacono as dateDeacon,
	  m.diacono_local_cons as localDeacon,
	  m.dt_consag_presbitero as dateElder,
	  m.presbitero_local_cons as localElder,
	  m.dt_consag_evangelista as dateEvangelist,
	  m.evangelista_convencao as localEvangelist,
	  m.dt_consag_pastor as dateShepherd,
	  m.pastor_convencao as localShepherd,
	  m.teologico as nameCouseTheologicalShepherd
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
INNER JOIN adm_titulos t ON m.id_titulo = t.id_titulo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;
```

Após, inserir na tabela cred8_member_eclesiastic.

### Cred 8 Member Register

```sql
WITH deduplicados AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(cpf), '')) ORDER BY id_membro) AS rn_cpf,
        ROW_NUMBER() OVER (PARTITION BY UPPER(NULLIF(TRIM(rg), '')) ORDER BY id_membro) AS rn_rg,
        ROW_NUMBER() OVER (PARTITION BY id_membro ORDER BY id_membro) AS rn_code_member
    FROM adm_membro
)
SELECT
    gen_random_uuid() AS id,
    m.id_membro as cred8MemberId,
	COALESCE(m.registro, 0) as register,
	COALESCE(m.id_membro_local, 0) as registerLocal,
	COALESCE(m.id_convencao_estadual, 0) as confradesp,
	COALESCE(m.id_convencao_estadual, 0) as cgadb,
    m.id_membro as code,
    m.dt_admitido as admissionDate,
    m.dt_alteracao as changeDate,
CASE 
    WHEN m.origem = '1' THEN 'Catolicismo'
    WHEN m.origem = '2' THEN 'Lar evangélico'
    WHEN m.origem = '3' THEN 'Espiritismo'
    WHEN m.origem = '4' THEN 'Outros credos'
    ELSE 'Não informado'
END AS origin
FROM deduplicados m
INNER JOIN adm_motivo mo ON m.id_motivo = mo.id_motivo
WHERE 
      (NULLIF(TRIM(m.cpf), '') IS NULL OR m.rn_cpf = 1)
  AND (NULLIF(TRIM(m.rg), '') IS NULL OR m.rn_rg  = 1)
  AND m.rn_code_member = 1
ORDER BY m.id_membro;

```

Obs: Na hora da inserção, na parte de mapping do dbeaver, para as colunas *register, registerLocal, confradesp e cgadb* marcar o transform expression e colocar

```sql
register == 0 ? null : register
registerlocal == 0 ? null : registerlocal
confradesp == 0 ? null : confradesp
cgadb == 0 ? null : cgadb
```

Após, inserir na tabela cred8_member_register.

## Usuário Admin para teste

Adicionar manualmente nas tabelas `users` o valor:

```sql
INSERT INTO MinisterioBelemMigration3.users (id,name,cpf,password,`role`,isBlock,gender,birthDate,civilStatus,cityOfBirth,countryOfBirth,nationality,instructionLevel,profession,fatherName,motherName,loginExpirationDate,isActiveAccount,firstLogin,memberRequest,codeMember,termsOfUseAccepted,usingSystem,updateDate,amountOfInvalidLogin,titleId,reasonId)
	VALUES ('000655d2-ccd9-457f-8b66-7b6c86461f35','TESTE DE CODIGO','24410931180','$2a$12$b.YxgG2UHzo5Tg7bYJhKYOFG0YS/TjL3ncNcUoCzZW632cQMXQXP2','SUPERADMIN',0,'Masculino','1924-02-10 00:00:00','Casado','NÃO INFORMADA','BRASIL','Brasileiro','2 Grau Tec.','NAO INFORMADA','NAO INFORMADO','NAO INFORMADO','2029-09-29 18:40:44',1,1,0,1931437,1,1,'2025-09-17 13:50:33',0,6,16);
```

Adicionar os registros nas tabelas complementares:

```sql
INSERT INTO user_role (userId,roleId)
	VALUES ('000655d2-ccd9-457f-8b66-7b6c86461f35',4);
	
INSERT INTO user_contact (id,zipCode,address,`number`,district,city,state,email,contactPhone,fixedPhone,userId)
	VALUES ('000655d2-ccd9-457f-8b66-7b6c86461f60','10701050','RUA TESTE DE CODIGO','20','JARDIM TESTE','SAO PAULO','SP','emailtesteteste@teste.com','988776655','99887766','000655d2-ccd9-457f-8b66-7b6c86461f35');

INSERT INTO user_registers (id,register,code,reason,changeDate,admissionDate)
	VALUES ('000655d2-ccd9-457f-8b66-7b6c86461f87','999999','888888',14,'2015-08-12 00:00:00','2015-08-12 00:00:00');

//Esse aquii verificar se ja nao tem
INSERT INTO user_congregation (id,waterBaptismDate,admittedBy,issueDate,sectorId,congregationChurchId,userId)
	VALUES ('000655d2-ccd9-457f-8b66-7b6c86461f55','2023-05-28 00:00:00','BATISMO','1999-10-31 00:00:00','1',612,'000655d2-ccd9-457f-8b66-7b6c86461f35');

```

# Dados Migrados

| Nome❌⏳✅ | Local | Homol | Simulação Migração | Migração 22/09 | Migração 29/09 |
| --- | --- | --- | --- | --- | --- |
| Cred8 Member | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cred8 Member Congregation | ✅ | ✅ | ✅ | ✅ |  |
| Cred8 Member Contact | ✅ | ✅ | ✅ | ✅ |  |
| Cred8 Member Eclesiastic | ✅ | ✅ | ✅ | ✅ |  |
| Cred8 Member Register | ✅ | ✅ | ✅ | ✅ |  |
| Cities | ✅ | ✅ | ✅ | ✅ |  |
| Congregation | ✅ | ✅ | ✅ | ✅ | ✅ |
| Contact | ✅ | ✅ | ✅ | ✅ | ✅ |
| Congregation Address | ✅ | ✅ | ✅ | ✅ | ✅ |
| Countries | ✅ | ✅ | ✅ | ✅ |  |
| Certificate Value | ✅ | ✅ | ✅ | ✅ |  |
| Group | ✅ | ✅ | ✅ | ✅ | ✅ |
| Little Wallet Value | ✅ | ✅ | ✅ | ✅ |  |
| Permission | ✅ | ✅ | ✅ | ✅ | ✅ |
| Permission Role | ✅ | ✅ | ✅ | ✅ | ✅ |
| Positions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Positions Group | ✅ | ✅ | ✅ | ✅ | ✅ |
| Reason | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role | ✅ | ✅ | ✅ | ✅ | ✅ |
| Role Access Level | ✅ | ✅ | ✅ | ✅ | ✅ |
| Sector | ✅ | ✅ | ✅ | ✅ | ✅ |
| Sed congregation | ✅ | ✅ | ✅ | ✅ | ✅ |
| States | ✅ | ✅ | ✅ | ✅ |  |
| Title | ✅ | ✅ | ✅ | ✅ | ✅ |
| User Congregation | ✅ | ✅ | ✅ | ✅ | ✅ |
| User Contact | ✅ | ✅ | ✅ | ✅ | ✅ |
| User Ecclesiastic | ✅ | ✅ | ✅ | ✅ | ✅ |
| User Finance | ✅ | ✅ | ✅ | ✅ | ✅ |
| User History | ✅ | ✅ | ✅ | ✅ | ✅ |
| User Registers | ✅ | ✅ | ✅ | ✅ | ✅ |
| Users | ✅ | ✅ | ✅ | ✅ | ✅ |
| Worship Days | ✅ | ✅ | ✅ | ✅ | ✅ |

# Horas De Migração

| Descrição | Horas Local | Horas na Vm |
| --- | --- | --- |
| Dump do Banco Cred8 | 1:20 |  |
| Jogar Dump em um Postgre Local e configurar | 0:45 |  |
| Configurações do banco de dados no GCP, Rodar migrations, seeders | 1:15 |  |
| Export e Import Group, Title e Reason | 0:10 | 0:15 |
| Import de Users | 2:20 | 0:22 |
| Import Sector e Congregation | 0:10 | 0:08 |
| Import User Congregation | 1:55 | 0:16 |
| Import User Eclesiastic | 1:25 | 0:15 |
| Import User Finance | 0:10 | 0:01 |
| Import de User Registers | 2:00 | 0:25 |
| Import de User Contact | 2:00 | 0:13 |
| Import de User History | 1:25 | 0:03 |
| Import Positions Group and Positions | 0:10 | 0:03 |
| Import Permission, Role, Permission Role e Role Access Level | 0:25 | 0:15 |
| Import Country, State, Cities | 0:05 | 0:05 |
| Import Worship Days e Congregation Address | 0:10 | 0:05 |
| Import Sed Congregation | 0:10 | 0:02 |
| Import Cred 8 Member | 1:45 |  0:17 |
| Import Cred 8 Member Congregation | 1:20 | 0:13 |
| Import Cred8 Member Contact | 1:10 | 0:13 |
| Import Cred8 Member Eclesiastic | 1:25 | 0:15 |
| Import de Cred8 Member Registers | 1:55 | 0:16 |
|  |  |  |
| TOTAL | 22:05 |  |