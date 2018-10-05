use information_schema;

select count(*), info from processlist where info<>'' group by substring(info, 1, 40);
