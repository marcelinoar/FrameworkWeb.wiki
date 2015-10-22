# ABM con relaciones uno a muchos:
Puede tener relaciones uno a muchos o muchos a muchos, es lo mismo. Tomamos el ejemplo de la clase Usuario que tiene relaciones uno a muchos con la clase Grupo.

### En la entidad de Grupo:
* Debe implementar un metodo que traiga todos sus items relacionados. Por ejemplo: GetGruposDeUsuario () devuelve todos los grupos relacionados con un usuario. 

* Los objetos que devuelven no tienen cargadas las relaciones de ellos mismos (osea que solo carga un nivel) a diferencia de leer el objeto con el metodo leer(). Esto es asi para evitar referencias circulares

### En la entidad Usuario:
* Incluir la referencia a Grupo.php
* En el metodo Leer () debemos cargar las instancias de grupos relacionados llamando a 
```
#!javascript
Grupo::GetGruposDeUsuario ($this->id);
```

* En el metodo Borrar () debemos borrar los registros de relacion y borrar las lineas autogeneradas que hacen esto:

```
#!javascript
    foreach ($this->grupos as $item) {
        $item->Borrar ();
    }

```

* Debemos crear dos funciones que se encarguen de crear la relacion y borrar la relacion.
```
#!javascript
	protected function CrearRelacionGrupo ($usuarioId, $grupoId) {
		global $conn;

		$conn->Execute ("INSERT INTO UsuarioGrupo (iGrupoId, iUsuarioId) VALUES ($grupoId, $usuarioId)");
	}

	protected function BorrarRelacionGrupo ($usuarioId, $grupoId) {
		global $conn;

		$conn->Execute ("DELETE FROM UsuarioGrupo WHERE iUsuarioId = $usuarioId AND iGrupoId = $grupoId");
	}	
```

* Borrar del insert autogenerado la parte donde se insertan los campos relacion.
* En el metodo Actualizar () usamos esta funcion para guardar las relaciones

```
#!javascript

	$this->ActualizarCampoRelacionUnoAMuchos  ($campos, "grupos", "grupoId", "id", "CrearRelacionGrupo", 
"BorrarRelacionGrupo");
```

### En FormularioController.php:
* En el metodo Crear () asignamos directamente lo que recibimos en $grupos a $this->grupos

```
#!javascript

	$e->grupos = $grupos;
```

### En el modelo Usuario.js:
* Tener cuidado con los includes de no incluir refreerncias circulares.
