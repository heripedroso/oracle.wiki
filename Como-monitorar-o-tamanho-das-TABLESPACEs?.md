1. Monitora o espaço ocupado nas tablespaces
`select * from dba_tablespace_usage_metrics order by 1`

2. Exibe os arquivos DBF de acordo com a tablespace selecionada
```
select
         file_id,
         tablespace_name,
         FILE_NAME,
         round(bytes/1024/1024) size_mb,
         blocks,
         autoextensible,
         increment_by,
         round(maxbytes/1024/1024) max_mb
from
         dba_data_files
where
         tablespace_name in ('MV2000_L') --Exemplo
order by
         1;
```


3. Exibe os arquivos da tablespace TEMP
```
select
         file_id,
         tablespace_name,
         FILE_NAME,
         round(bytes/1024/1024) size_mb,
         blocks,
         autoextensible,
         increment_by,
         round(maxbytes/1024/1024) max_mb
from
         dba_temp_files
order by
         1;         
```
         
4. Adiciona arquivos DBF em tablespace
`ALTER TABLESPACE MV2000_L ADD DATAFILE '/u02/oradata/prd/mv2000_l17.dbf' SIZE 4G autoextend on next 128M maxsize 4G`

5. Adiciona arquivos DBF em tablespace SYSTEM
`ALTER TABLESPACE SYSTEM ADD DATAFILE '/u02/oradata/prd/system02.dbf' SIZE 2G autoextend on next 128M maxsize 2G`

6. Adiciona arquivos DBF em tablespace TEMP
`ALTER TABLESPACE TEMP ADD TEMPFILE '/u02/oradata/prd/temp05.dbf' SIZE 4G autoextend on next 128M maxsize 4G`
