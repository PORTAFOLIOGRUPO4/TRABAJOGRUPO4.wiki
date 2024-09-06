
![image](https://github.com/user-attachments/assets/f47935a4-7a4d-4ad3-9722-83ad252418cd)

## --- INSERTAR DATOS A TABLA VUELO DETALLE---

### -- Utilizar una tabla temporal para generar los datos
### CREATE TABLE #tmp_vuelo_detalle (
###     Vuelo_numero_id INT,
###     Fecha_inicio_real DATE,
###     Hora_inicio_real TIME,
###     Fecha_llegada_real DATE,
###     Hora_llegada_real TIME,
###     Avion_id INT
### );

### -- Declarar variables para fechas y hora
### DECLARE @fecha_inicio DATE = '2023-01-01';
### DECLARE @fecha_fin DATE = '2024-06-30'; -- Ajustar la fecha final según sea necesario
### DECLARE @hora_inicio_real TIME;
### DECLARE @hora_inicio_programada TIME;
### DECLARE @hora_llegada_real TIME;
### DECLARE @avion_id INT;
### DECLARE @vuelo_numero_id INT; -- Declarar la variable aquí para que esté disponible
### DECLARE @fecha_actual DATE;

### -- Cursor para recorrer los vuelos y generar los datos
### DECLARE cur CURSOR FOR
### SELECT Vuelo_numero_id, Hora_inicio_programada
### FROM grupo04.vuelo_numero;

### OPEN cur;

### FETCH NEXT FROM cur INTO @vuelo_numero_id, @hora_inicio_programada;

### WHILE @@FETCH_STATUS = 0
### BEGIN
###     -- Inicializar fecha actual para cada iteración del cursor
###     SET @fecha_actual = @fecha_inicio;
###     
###     -- Generar datos para cada vuelo repetido 546 veces
###     DECLARE @contador INT = 1;

###     WHILE @fecha_actual <= @fecha_fin AND @contador <= 546
###     BEGIN
###         -- Generar Hora_inicio_real sumando entre 0 a 15 minutos a Hora_inicio_programada
###         DECLARE @minutos_aleatorios INT = ROUND(RAND() * 15, 0);
###         SET @hora_inicio_real = DATEADD(MINUTE, @minutos_aleatorios, @hora_inicio_programada);

###         -- Generar Hora_llegada_real sumando 1.5 horas a Hora_inicio_real
###         SET @hora_llegada_real = DATEADD(HOUR, 1.5, @hora_inicio_real);

###         -- Asignar Avion_id según el Vuelo_numero_id
###         SET @avion_id = CASE
###                             WHEN @vuelo_numero_id IN (1011, 1012, 1013, 1014, 1023, 1024)
###                                 THEN 6
###                             ELSE 2
###                         END;

###         -- Insertar en la tabla temporal
###         INSERT INTO #tmp_vuelo_detalle (Vuelo_numero_id, Fecha_inicio_real, Hora_inicio_real, Fecha_llegada_real, Hora_llegada_real, Avion_id)
###         VALUES (@vuelo_numero_id, @fecha_actual, @hora_inicio_real, @fecha_actual, @hora_llegada_real, @avion_id);

###         SET @fecha_actual = DATEADD(DAY, 1, @fecha_actual);
###         SET @contador = @contador + 1;
###     END;

###     FETCH NEXT FROM cur INTO @vuelo_numero_id, @hora_inicio_programada;
### END;

### CLOSE cur;
### DEALLOCATE cur;

### -- Insertar los datos generados en la tabla final grupo04.vuelo_detalle
### INSERT INTO grupo04.vuelo_detalle (Vuelo_numero_id, Fecha_inicio_real, Hora_inicio_real, Fecha_llegada_real, Hora_llegada_real, Avion_id)
### SELECT Vuelo_numero_id, Fecha_inicio_real, Hora_inicio_real, Fecha_llegada_real, Hora_llegada_real, Avion_id
### FROM #tmp_vuelo_detalle;

### -- Eliminar la tabla temporal después de insertar los datos
### DROP TABLE #tmp_vuelo_detalle;


### --- INSERTAR DATOS A TABLA BOLETOS---

### -- Declaración de variables
### DECLARE @contador INT = 1;
### DECLARE @vuelo_id INT, @pasajero_id INT, @tipo_cabina_id INT;
### DECLARE @precio_final DECIMAL(10, 2), @fecha_compra DATE;
### DECLARE @nombre_mes NVARCHAR(20), @ANIO NVARCHAR(4), @valor_mes NVARCHAR(2), @PERIODO NVARCHAR(20);

### -- Bucle para insertar los datos
### WHILE @contador <= 36000
### BEGIN
###     -- Generación de datos aleatorios
###     SET @vuelo_id = FLOOR(RAND() * 21840) + 1;
###     SET @pasajero_id = @contador + 5;
###     
###     -- Determinar tipo_cabina_id con 90% de probabilidad para el valor 1
###     IF (RAND() <= 0.9)
###         SET @tipo_cabina_id = 1;
###     ELSE
###         SET @tipo_cabina_id = 2;
###     
###     -- Generar precio final aleatorio entre 50 y 180
###     SET @precio_final = ROUND(RAND() * (180 - 50) + 50, 2);
###     
###     -- Generar fecha de compra aleatoria dentro de un rango de 548 días a partir del 1 de julio de 2024
###     SET @fecha_compra = DATEADD(DAY, ROUND(RAND() * 548, 0), '2024-07-01');
###     
###     -- Obtener el nombre del mes en español
###     SET @nombre_mes = 
###         CASE MONTH(@fecha_compra)
###             WHEN 1 THEN 'ENERO'
###             WHEN 2 THEN 'FEBRERO'
###             WHEN 3 THEN 'MARZO'
###             WHEN 4 THEN 'ABRIL'
###             WHEN 5 THEN 'MAYO'
###             WHEN 6 THEN 'JUNIO'
###             WHEN 7 THEN 'JULIO'
###             WHEN 8 THEN 'AGOSTO'
###             WHEN 9 THEN 'SETIEMBRE'
###             WHEN 10 THEN 'OCTUBRE'
###             WHEN 11 THEN 'NOVIEMBRE'
###             WHEN 12 THEN 'DICIEMBRE'
###         END;
###     
###     -- Obtener el año y el valor del mes como número
###     SET @ANIO = CAST(YEAR(@fecha_compra) AS NVARCHAR(4));
###     SET @valor_mes = RIGHT('0' + CAST(MONTH(@fecha_compra) AS NVARCHAR(2)), 2); -- Asegura que el mes tenga dos dígitos
###     
###     -- Formatear el Periodo_id
###     SET @PERIODO = @ANIO + '_' + @valor_mes;

###     -- Insertar en la tabla grupo04.boletos
###     BEGIN TRY
###         INSERT INTO grupo04.boletos (Vuelo_id, Pasajero_id, tipo_cabina_id, Precio_Final, Fecha_Compra, nombre_mes, ANIO, valor_mes, PERIODO)
###         VALUES (@vuelo_id, @pasajero_id, @tipo_cabina_id, @precio_final, @fecha_compra, @nombre_mes, @ANIO, @valor_mes, @PERIODO);
###     END TRY
###     BEGIN CATCH
###         -- Manejo de errores
###         PRINT 'Error al insertar registro: ' + ERROR_MESSAGE();
###     END CATCH;

###     -- Incrementar contador
###     SET @contador = @contador + 1;
### END;

![image](https://github.com/user-attachments/assets/97a369d1-7a9c-4827-9340-cdc4f73c7b4d)


![image](https://github.com/user-attachments/assets/7dde3310-df5c-4eee-801a-440cd4c9385d)


![image](https://github.com/user-attachments/assets/c81da185-52f3-4d60-986a-b5aebfcb22aa)


![image](https://github.com/user-attachments/assets/8b4772e6-4805-4127-a14c-942d9efb98a3)


## ---PREGUNTA 1 - ¿Cuál es la participación mensual de mercado en base a boletos vendidos a nivel nacional por LATAM en los últimos 12 meses y la facturación correspondiente?


### SELECT 
###     b.PERIODO,
###     b.total_boletos_latam,
###     c.total_boletos_nacional,
###     ROUND((b.total_boletos_latam * 100.0 / c.total_boletos_nacional), 2) AS participacion_porcentaje,
###     b.total_facturacion_latam AS facturacion
### FROM 
###     (
###         SELECT 
###             b.PERIODO,
###             COUNT(b.boleto_id) AS total_boletos_latam,
###             SUM(b.precio_final) AS total_facturacion_latam
###         FROM 
###             grupo04.boletos b
###         WHERE 
###             b.PERIODO >= CAST(YEAR(GETDATE()) - 1 AS VARCHAR(4)) + '_01'
###         GROUP BY 
###             b.PERIODO
###     ) AS b
### JOIN 
###     (
###         SELECT 
###             v.PERIODO,
###             SUM(v.cantidad_boletos) AS total_boletos_nacional
###         FROM 
###             grupo04.vuelo_mercado_nacional v
###         WHERE 
###             v.PERIODO >= CAST(YEAR(GETDATE()) - 1 AS VARCHAR(4)) + '_01'
###         GROUP BY 
###             v.PERIODO
###     ) AS c
### ON 
###     b.PERIODO = c.PERIODO
### ORDER BY 
###     b.PERIODO DESC;

![image](https://github.com/user-attachments/assets/b355cfcf-7532-470e-9fe3-b5585e7e0b55)


## ---PREGUNTA 2 - ¿Cuales son los 5 destinos de LATAM que han tenido mayor crecimiento interanual en junio 2024 en porcentaje y cantidad de pasajeros?

 
### SELECT 
###     j24.destino,
###     ISNULL(j23.boletos_junio_2023, 0) AS boletos_junio_2023,
###     j24.boletos_junio_2024,
###     (j24.boletos_junio_2024 - ISNULL(j23.boletos_junio_2023, 0)) AS crecimiento_cantidad,
###     CASE
###         WHEN ISNULL(j23.boletos_junio_2023, 0) = 0 THEN 100.0
###         ELSE ROUND(((j24.boletos_junio_2024 - ISNULL(j23.boletos_junio_2023, 0)) * 100.0 / ISNULL(j23.boletos_junio_2023, 1)), 2)
###     END AS crecimiento_porcentaje
### FROM 
###     (
###         SELECT 
###             a.ciudad AS destino,
###             COUNT(b.boleto_id) AS boletos_junio_2024
###         FROM 
###             grupo04.boletos b
###         JOIN 
###             grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###         JOIN 
###             grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###         JOIN 
###             grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###         WHERE 
###             b.nombre_mes = 'Junio' 
###             AND b.ANIO = 2024
###         GROUP BY 
###             a.ciudad
###     ) AS j24
### LEFT JOIN 
###     (
###         SELECT 
###             a.ciudad AS destino,
###             COUNT(b.boleto_id) AS boletos_junio_2023
###         FROM 
###             grupo04.boletos b
###         JOIN 
###             grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###         JOIN 
###             grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###         JOIN 
###             grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###         WHERE 
###             b.nombre_mes = 'Junio' 
###             AND b.ANIO = 2023
###         GROUP BY 
###             a.ciudad
###     ) AS j23 ON j24.destino = j23.destino
### ORDER BY 
###     crecimiento_porcentaje DESC;

![image](https://github.com/user-attachments/assets/37d3faa3-c0b2-4a84-bccc-40212ba8d21c)


## ---PREGUNTA 3 - ¿Cuales son los 10 destinos con mayor participación de LATAM en base a boletos vendidos a nivel nacional de manera mensual en el 2024?

### SELECT TOP 10
###     ba.destino,
###     ba.cantidad_boletos,
###     ROUND((ba.cantidad_boletos * 100.0 / t.total_boletos_nacional), 2) AS participacion_porcentaje
### FROM 
###     (
###         SELECT 
###             a.ciudad AS destino,
###             COUNT(b.boleto_id) AS cantidad_boletos
###         FROM 
###             grupo04.boletos b
###         JOIN 
###             grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###         JOIN 
###             grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###         JOIN 
###             grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###         WHERE 
###             b.ANIO = 2024
###         GROUP BY 
###             a.ciudad
###     ) AS ba
### CROSS JOIN 
###     (
###         SELECT 
###             SUM(cantidad_boletos) AS total_boletos_nacional
###         FROM 
###             (
###                 SELECT 
###                     a.ciudad AS destino,
###                     COUNT(b.boleto_id) AS cantidad_boletos
###                 FROM 
###                     grupo04.boletos b
###                 JOIN 
###                     grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###                 JOIN 
###                     grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###                 JOIN 
###                     grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###                 WHERE 
###                     b.ANIO = 2024
###                 GROUP BY 
###                     a.ciudad
###             ) AS subquery
###     ) AS t
### ORDER BY 
###     participacion_porcentaje DESC;

![image](https://github.com/user-attachments/assets/32d1ca87-0190-45f5-a878-091e46daf828)


## ---PREGUNTA 4 - ¿ En que mes del año 2024 LATAM vendio más boletos?

### SELECT TOP 10
###     nombre_mes AS Mes,
###     COUNT(b.boleto_id) AS Boletos_Vendidos
### FROM 
###     grupo04.boletos b
### WHERE 
###     b.ANIO = 2024
### GROUP BY 
###     nombre_mes
### ORDER BY 
###     Boletos_Vendidos DESC;

![image](https://github.com/user-attachments/assets/30c6c9ef-976f-4627-915e-a977b471aaa6)


## ---PREGUNTA 5 - ¿ Cuantos pasajeros extranjeros se ha transportado mensualmente durante el año 2024 ?

### SELECT 
###     b.nombre_mes AS Mes,
###     COUNT(CASE WHEN p.nacionalidad <> 'Peruana' THEN b.boleto_id END) AS Pasajeros_Extranjeros,
###     COUNT(CASE WHEN p.nacionalidad = 'Peruana' THEN b.boleto_id END) AS Pasajeros_Nacionales
### FROM 
###     grupo04.boletos b
### JOIN 
###     grupo04.pasajero p ON b.pasajero_id = p.pasajero_id
### WHERE 
###     b.ANIO = 2024
### GROUP BY 
###     b.nombre_mes
### ORDER BY 
###     CASE b.nombre_mes
###         WHEN 'Enero' THEN 1
###         WHEN 'Febrero' THEN 2
###         WHEN 'Marzo' THEN 3
###         WHEN 'Abril' THEN 4
###         WHEN 'Mayo' THEN 5
###         WHEN 'Junio' THEN 6
###         WHEN 'Julio' THEN 7
###         WHEN 'Agosto' THEN 8
###         WHEN 'Septiembre' THEN 9
###         WHEN 'Octubre' THEN 10
###         WHEN 'Noviembre' THEN 11
###         WHEN 'Diciembre' THEN 12
###     END;

![image](https://github.com/user-attachments/assets/92aae4c3-b83e-4f8c-92ca-af03a85a2d9b)


## ---PREGUNTA 6 - ¿Cuáles son los 10 destinos de LATAM que han tenido el menor porcentaje boletos vendidos en cabina business a nivel nacional durante el 2024?

### SELECT TOP 10
###     b.destino,
###     b.total_boletos_business,
###     ROUND((b.total_boletos_business * 100.0 / pt.total_boletos_business_nacional), 2) AS porcentaje_business
### FROM (
###     SELECT
###         a.ciudad AS destino,
###         COUNT(b.boleto_id) AS total_boletos_business
###     FROM
###         grupo04.boletos b
###     JOIN
###         grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###     JOIN
###         grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###     JOIN
###         grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###     WHERE
###         b.ANIO = 2024
###         AND b.tipo_cabina_id = 2
###     GROUP BY
###         a.ciudad
### ) AS b
### CROSS JOIN (
###     SELECT
###         SUM(total_boletos_business) AS total_boletos_business_nacional
###     FROM (
###         SELECT
###             COUNT(b.boleto_id) AS total_boletos_business
###         FROM
###             grupo04.boletos b
###         JOIN
###             grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
###         JOIN
###             grupo04.vuelo_numero vn ON vd.vuelo_numero_id = vn.vuelo_numero_id
###         JOIN
###             grupo04.aeropuertos a ON vn.aeropuerto_destino_id = a.aeropuerto_id
###         WHERE
###             b.ANIO = 2024
###             AND b.tipo_cabina_id = 2
###         GROUP BY
###             a.ciudad
###     ) AS subquery
### ) AS pt
### ORDER BY
###     porcentaje_business ASC;

![image](https://github.com/user-attachments/assets/8fcc5c16-f74e-457f-95d3-b5cbc49610df)


## ---PREGUNTA 7 - ¿Qué tipo de cabina ha tenido el mayor crecimiento interanual en porcentaje de boletos vendidos en junio 2024?

### SELECT
###     t.nombre AS tipo_cabina,
###     ROUND(
###         CASE
###             WHEN ISNULL(bj23.boletos_vendidos, 0) = 0 THEN NULL
###             ELSE ((bj24.boletos_vendidos - ISNULL(bj23.boletos_vendidos, 0)) * 100.0 / ISNULL(bj23.boletos_vendidos, 0))
###         END, 2
###     ) AS crecimiento_porcentaje
### FROM
###     (
###         SELECT
###             b.tipo_cabina_id,
###             COUNT(b.boleto_id) AS boletos_vendidos
###         FROM
###             grupo04.boletos b
###         WHERE
###             b.nombre_mes = 'Junio'
###             AND b.ANIO = 2024
###         GROUP BY
###             b.tipo_cabina_id
###     ) AS bj24
### LEFT JOIN
###     (
###         SELECT
###             b.tipo_cabina_id,
###             COUNT(b.boleto_id) AS boletos_vendidos
###         FROM
###             grupo04.boletos b
###         WHERE
###             b.nombre_mes = 'Junio'
###             AND b.ANIO = 2023
###         GROUP BY
###             b.tipo_cabina_id
###     ) AS bj23
###     ON bj24.tipo_cabina_id = bj23.tipo_cabina_id
### JOIN
###     grupo04.tipo_cabina t
###     ON bj24.tipo_cabina_id = t.tipo_cabina_id
### ORDER BY
###     crecimiento_porcentaje DESC;

![image](https://github.com/user-attachments/assets/a266805c-887f-4c89-a61b-66b5cddf7222)


## ---PREGUNTA 8 - ¿Cuál es el top 3 de meses con la mayor cantidad de boletos vendidos durante el 2024?

### SELECT TOP 10
###     b.nombre_mes,
###     COUNT(b.boleto_id) AS boletos_vendidos
### FROM
###     grupo04.boletos b
### WHERE
###     b.ANIO = 2024
### GROUP BY
###     b.nombre_mes
### ORDER BY
###     boletos_vendidos DESC,
###     CASE b.nombre_mes
###         WHEN 'Enero' THEN 1
###         WHEN 'Febrero' THEN 2
###         WHEN 'Marzo' THEN 3
###         WHEN 'Abril' THEN 4
###         WHEN 'Mayo' THEN 5
###         WHEN 'Junio' THEN 6
###         WHEN 'Julio' THEN 7
###         WHEN 'Agosto' THEN 8
###         WHEN 'Septiembre' THEN 9
###         WHEN 'Octubre' THEN 10
###         WHEN 'Noviembre' THEN 11
###         WHEN 'Diciembre' THEN 12
###     END;

![image](https://github.com/user-attachments/assets/71f9d5ad-7d62-4dd2-a52f-340ba40b955a)


## ---PREGUNTA 9 - ¿Cuáles son los 5 destinos de LATAM con mayor facturación mensual en el 2024?


### SELECT TOP 5
###     a.ciudad AS Destino,
###     SUM(b.precio_final) AS Facturacion
### FROM
###     grupo04.boletos b
### JOIN
###     grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
### JOIN
###     grupo04.vuelo_numero v ON vd.vuelo_numero_id = v.vuelo_numero_id
### JOIN
###     grupo04.aeropuertos a ON v.aeropuerto_destino_id = a.aeropuerto_id
### WHERE
###     b.fecha_compra BETWEEN '2024-01-01' AND '2024-12-31'
### GROUP BY
###     a.ciudad
### ORDER BY
###     Facturacion DESC;

![image](https://github.com/user-attachments/assets/85545446-0ae5-496d-a8cc-09d0d881cfc8)


## ---PREGUNTA 10 - ¿Cuál es el top 5 de destinos con mayor boletos vendidos a mujeres en junio 2024 en porcentaje y facturación?

### SELECT TOP 5
###     a.ciudad AS Destino,
###     COUNT(b.boleto_id) AS Total_Boletos,
###     ROUND((COUNT(b.boleto_id) * 100.0 / (SELECT COUNT(b2.boleto_id) 
###                                            FROM grupo04.boletos b2 
###                                            JOIN grupo04.pasajero p2 ON b2.pasajero_id = p2.pasajero_id 
###                                            WHERE b2.fecha_compra BETWEEN '2024-06-01' AND '2024-06-30' 
###                                            AND p2.sexo = 'F')), 2) AS Porcentaje
### FROM
###     grupo04.boletos b
### JOIN
###     grupo04.vuelo_detalle vd ON b.vuelo_id = vd.vuelo_id
### JOIN
###     grupo04.vuelo_numero v ON vd.vuelo_numero_id = v.vuelo_numero_id
### JOIN
###     grupo04.aeropuertos a ON v.aeropuerto_destino_id = a.aeropuerto_id
### JOIN
###     grupo04.pasajero p ON b.pasajero_id = p.pasajero_id
### WHERE
###     b.fecha_compra BETWEEN '2024-06-01' AND '2024-06-30'
###     AND p.sexo = 'F'
### GROUP BY
###     a.ciudad
### ORDER BY
###     Total_Boletos DESC;

![image](https://github.com/user-attachments/assets/0b67705b-628e-4c77-aa35-b7838a5ea419)





