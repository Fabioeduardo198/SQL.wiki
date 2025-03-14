* Para listar todas as JOBS do Banco execute a seguinte query:



SELECT 
    job_id, 
    name, 
    enabled, 
    description, 
    date_created, 
    date_modified 
FROM 
    msdb.dbo.sysjobs

-- Filtrar JOB por nome
WHERE NAME LIKE '%  NOME_DA_JOB_CONTEM  %'