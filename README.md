# Sistema de Hospital

Sistema de gestión hospitalaria desarrollado en Java con JPA/Hibernate y PostgreSQL.

## Autores
- Jonathan Javier Soberanis Castillo
- Javier Augusto Estrada Gordillo

### Base de Datos
```bash
docker run --name postgres-jpql -e POSTGRES_PASSWORD=admin123 -p 5433:5432 -d postgres
docker exec -it postgres-jpql psql -U postgres -c "CREATE DATABASE sistema_hospital;"
```


## Estructura del Proyecto

```
src/main/java/com/darwinruiz/hospital/
├── models/          # Entidades JPA
├── services/        # Lógica de negocio
├── repositories/    # Acceso a datos
├── console/         # Interfaz de usuario
├── enums/          # Enumeraciones
├── exceptions/     # Excepciones personalizadas
└── utils/          # Utilidades
```

## Funcionalidades

1. **Registrar paciente**
2. **Crear/editar historial médico**
3. **Registrar médico**
4. **Agendar cita**
5. **Cambiar estado de cita**
6. **Consultas avanzadas**
7. **Eliminar registros**
8. **Semilla de datos**
