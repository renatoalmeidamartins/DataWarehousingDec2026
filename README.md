# DataWarehousingDec2026

## Acesso a material, laboratorio e pesquisa
- [Labs e material](https://us-east-1.student.classrooms.aws.training/class/ilt%23gP2yRtZLjVHjKXxRPpQvQT)
## Links do curso
### Dia 1
- [What’s the Difference Between an ACID and a BASE Database?](https://aws.amazon.com/compare/the-difference-between-acid-and-base-database/)
- [Dynamo: Amazon’s Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Announcing AWS Well-Architected Agent, an AI-powered intelligence to optimize your cloud environment (preview)](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/)
- [Lens Catalog for AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/lens-catalog.html)
- [Amazon Redshift and PostgreSQL](https://docs.aws.amazon.com/redshift/latest/dg/c_redshift-and-postgres-sql.html)
- [Amazon Redshift provisioned clusters](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-clusters.html) - atencao a quantidade de slices por no
- [Introducing Database Savings Plans for AWS Databases](https://aws.amazon.com/blogs/aws/introducing-database-savings-plans-for-aws-databases/)
- Em 2019, surge RA3:  [Amazon Redshift Update – Next-Generation Compute Instances and Managed, Analytics-Optimized Storage](https://aws.amazon.com/blogs/aws/amazon-redshift-update-next-generation-compute-instances-and-managed-analytics-optimized-storage/)
- [Compute capacity for Amazon Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-capacity.html)
- [Amazon Redshift announces Serverless Reservations, a new discounted pricing option offering up to 24% discount on Redshift Serverless](https://www.amazonaws.cn/en/new/2025/amazon-redshift-announces-serverless-reservations/)
- [Comparing Amazon Redshift Serverless to an Amazon Redshift provisioned data warehouse](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-console-comparison.html)
- [Database normalization](https://en.wikipedia.org/wiki/Database_normalization)
- [What is database normalization?](https://www.ibm.com/think/topics/database-normalization)
- Definição de objetos e atribuição de permissões
    - [Create table](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_NEW.html), especial atenção para a forma de definição de tabela temporária (com a palavra reservada temp, ou com o símbolo #)
    - [Grant](https://docs.aws.amazon.com/redshift/latest/dg/r_GRANT.html), atenção aos vários exemplos
    - [Role-based access control (RBAC)](https://docs.aws.amazon.com/redshift/latest/dg/t_Roles.html)
    - [Amazon Redshift system-defined roles](https://docs.aws.amazon.com/redshift/latest/dg/r_roles-default.html)
    - [Data types](https://docs.aws.amazon.com/redshift/latest/dg/c_Supported_data_types.html)
    - [SUPER type](https://docs.aws.amazon.com/redshift/latest/dg/r_SUPER_type.html)
    - [Semi-structured data in Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/dg/super-overview.html)
    - [Distribution styles](https://docs.aws.amazon.com/redshift/latest/dg/c_choosing_dist_sort.html)
    - [Choose the best distribution style](https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html)
    - Compressao
        - [ANALYZE COMPRESSION](https://docs.aws.amazon.com/redshift/latest/dg/)
        - [Compression encodings](https://docs.aws.amazon.com/redshift/latest/dg/c_Compression_encodings.html)
    - [Superusers](https://docs.aws.amazon.com/redshift/latest/dg/r_superusers.html)
### Links do dia 2
- [Precos de datasync](https://aws.amazon.com/datasync/pricing/)
- [Snowball edge descontinuado desde novembro de 2025](https://aws.amazon.com/blogs/storage/aws-snow-device-updates/), indicando o uso de DataSync ou [Data Transfer terminal](https://aws.amazon.com/data-transfer-terminal/faqs/)
- [Servicos e recursos da AWS disponiveis por regiao](https://builder.aws.com/build/capabilities/explore?tab=service-feature)
- Ainda no meio de 2022, anuncio de EMR serverless: [Available – Run Big Data Applications without Managing Servers](https://aws.amazon.com/blogs/aws/amazon-emr-serverless-now-generally-available-run-big-data-applications-without-managing-servers/)
- [Sintaxe do comando merge](https://docs.aws.amazon.com/redshift/latest/dg/r_MERGE.html)
- [Fontes de dados disponiveis para o comando COPY](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html#r_COPY-syntax-overview-data-source)
- [Amazon Redshift best practices for loading data](https://docs.aws.amazon.com/redshift/latest/dg/c_loading-data-best-practices.html)
- [Understand data delivery in Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/basic-deliver.html)
- [Materialized view no redshift](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-overview.html)
- [Understanding and optimizing materialized views in Amazon Redshift](https://aws.amazon.com/blogs/big-data/understanding-and-optimizing-materialized-views-in-amazon-redshift/)
- [Break data silos and stream your CDC data with Amazon Redshift streaming and Amazon MSK](https://aws.amazon.com/blogs/big-data/break-data-silos-and-stream-your-cdc-data-with-amazon-redshift-streaming-and-amazon-msk/)
- [Database Migration Step-by-Step Walkthroughs](https://docs.aws.amazon.com/dms/latest/sbs/dms-sbs-welcome.html)
- [Database Migration Step-by-Step Walkthroughs](https://docs.aws.amazon.com/dms/latest/sbs/dms-sbs-welcome.html)
- [What is zero-ETL?](https://aws.amazon.com/what-is/zero-etl/)
- [Zero-ETL integrations](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl-using.html)
- [AWS zero-ETL integration for self-managed database sources](https://docs.aws.amazon.com/dms/latest/userguide/zero-etl.html)
- [EMR File System (EMRFS)](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-fs.html)
- [Loading data from Amazon EMR](https://docs.aws.amazon.com/redshift/latest/dg/loading-data-from-emr.html)

### Links do dia 3
- Parte 1 de uma série com 7 artigos sobre GLue Data Quality: [Getting started with AWS Glue Data Quality from the AWS Glue Data Catalog](https://aws.amazon.com/blogs/big-data/getting-started-with-aws-glue-data-quality-from-the-aws-glue-data-catalog/)
- [Use the ApplyGuardrail API in your application](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html)
- Existente no Macie: [Quick reference: Managed data identifiers by type](https://docs.aws.amazon.com/macie/latest/user/mdis-reference-quick.html)
- [Managed Conformance Pack Catalog for AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/managed-conformance-pack-catalog.html)
- [Implement data quality checks on Amazon Redshift data assets and integrate with Amazon DataZone](https://aws.amazon.com/blogs/big-data/implement-data-quality-checks-on-amazon-redshift-data-assets-and-integrate-with-amazon-datazone/)
- [Token-oriented object notation - toon](https://github.com/toon-format/toon)
- [New Amazon Bedrock capabilities enhance data processing and retrieval](https://aws.amazon.com/blogs/aws/new-amazon-bedrock-capabilities-enhance-data-processing-and-retrieval/)