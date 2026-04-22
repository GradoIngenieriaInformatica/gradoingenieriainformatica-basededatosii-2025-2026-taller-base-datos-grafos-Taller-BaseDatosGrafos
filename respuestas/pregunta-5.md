MATCH (p1:Persona)-[:AMIGO_DE]->(p2:Persona)-[:AMIGO_DE]->(p3:Persona) 
WHERE p1 <> p3 AND NOT (p1)-[:AMIGO_DE]->(p3)
RETURN p1.nombre, count(DISTINCT p3) AS conexiones_indirectas 
ORDER BY conexiones_indirectas DESC 
LIMIT 1