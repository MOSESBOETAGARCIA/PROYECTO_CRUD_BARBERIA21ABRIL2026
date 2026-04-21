¡Excelente elección! Como arquitecto de software, te guiaré en esta práctica. Vamos a integrar el desarrollo móvil con **Flutter**, la potencia de **Firebase**, y la metodología de **Antigravity** (un framework conceptual para orquestación de agentes y flujos de trabajo) para que tus estudiantes no solo programen, sino que diseñen sistemas inteligentes.

---

## 1. Metodología Antigravity: Agentes y Roles

Antes de tocar el código, definimos la inteligencia detrás del proyecto. En **Antigravity**, dividimos las responsabilidades en entidades lógicas.

| Agente | Rol | Skill (Habilidad) |
| :--- | :--- | :--- |
| **Architect Agent** | Definir estructura | Generación de boilerplate y carpetas Clean Architecture. |
| **Firebase Agent** | Enlace de Datos | Configuración de `firebase_core` y `cloud_firestore`. |
| **CRUD Agent** | Lógica de Negocio | Operaciones Atómicas (Create, Read, Update, Delete). |
| **UI Agent** | Interfaz de Usuario | Construcción de formularios y listas reactivas. |

### Flujo de Trabajo (Workflow)
1.  **Input:** Definición del modelo (Empleado: nombre, edad, salario).
2.  **Process:** El Firebase Agent establece el túnel; el CRUD Agent genera las funciones.
3.  **Output:** El UI Agent renderiza los cambios en tiempo real mediante `Streams`.

---

## 2. Configuración Inicial y Estructura

### Paso 1: Creación del Proyecto
En tu terminal:
```bash
flutter create crudbarbero
cd crudbarbero
```

### Paso 2: Integración de Librerías
Edita tu `pubspec.yaml` para incluir las dependencias necesarias:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^3.0.0
  cloud_firestore: ^5.0.0
```
Luego ejecuta `flutter pub get`.

### Estructura de Carpetas Sugerida
```text
crudbarbero/
├── lib/
│   ├── agents/          # Lógica de Antigravity (Business Logic)
│   ├── models/          # Definición de Empleado
│   ├── screens/         # UI (Listado y Formulario)
│   ├── services/        # Configuración Firebase
│   └── main.dart        # Punto de entrada
```

---

## 3. Configuración en Consola Firebase
1.  Ve a [Firebase Console](https://console.firebase.google.com/).
2.  Crea un proyecto llamado **"BarberoCRUD"**.
3.  Añade una App (Android/iOS) y sigue el asistente para descargar el `google-services.json`.
4.  **Firestore:** Haz clic en "Firestore Database" -> "Crear base de datos" -> "Comenzar en modo prueba".

---

## 4. Implementación del Código Funcional

### El Modelo (`lib/models/employee_model.dart`)
```dart
class Employee {
  String id;
  String name;
  int age;
  double salary;

  Employee({required this.id, required this.name, required this.age, required this.salary});

  Map<String, dynamic> toMap() => {
    "name": name,
    "age": age,
    "salary": salary,
  };

  factory Employee.fromMap(String id, Map<String, dynamic> data) => Employee(
    id: id,
    name: data["name"] ?? '',
    age: data["age"] ?? 0,
    salary: (data["salary"] ?? 0).toDouble(),
  );
}
```

### El Agente CRUD (`lib/agents/crud_agent.dart`)
Este agente centraliza la lógica de **Antigravity**.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import '../models/employee_model.dart';

class CrudAgent {
  final CollectionReference _db = FirebaseFirestore.instance.collection('employees');

  // CREATE
  Future<void> addEmployee(String name, int age, double salary) {
    return _db.add({'name': name, 'age': age, 'salary': salary});
  }

  // READ (Stream para tiempo real)
  Stream<List<Employee>> get employees {
    return _db.snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Employee.fromMap(doc.id, doc.data() as Map<String, dynamic>)).toList());
  }

  // UPDATE
  Future<void> updateEmployee(String id, String name, int age, double salary) {
    return _db.doc(id).update({'name': name, 'age': age, 'salary': salary});
  }

  // DELETE
  Future<void> deleteEmployee(String id) {
    return _db.doc(id).delete();
  }
}
```

### La Interfaz de Usuario (`lib/screens/home_screen.dart`)


```dart
import 'package:flutter/material.dart';
import '../agents/crud_agent.dart';
import '../models/employee_model.dart';

class HomeScreen extends StatelessWidget {
  final CrudAgent _agent = CrudAgent();
  final TextEditingController _nameController = TextEditingController();
  final TextEditingController _ageController = TextEditingController();
  final TextEditingController _salaryController = TextEditingController();

  void _showForm(BuildContext context, {Employee? employee}) {
    if (employee != null) {
      _nameController.text = employee.name;
      _ageController.text = employee.age.toString();
      _salaryController.text = employee.salary.toString();
    }

    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (_) => Padding(
        padding: EdgeInsets.only(bottom: MediaQuery.of(context).viewInsets.bottom, left: 15, right: 15, top: 15),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(controller: _nameController, decoration: InputDecoration(labelText: 'Nombre')),
            TextField(controller: _ageController, decoration: InputDecoration(labelText: 'Edad'), keyboardType: TextInputType.number),
            TextField(controller: _salaryController, decoration: InputDecoration(labelText: 'Salario'), keyboardType: TextInputType.number),
            ElevatedButton(
              onPressed: () {
                if (employee == null) {
                  _agent.addEmployee(_nameController.text, int.parse(_ageController.text), double.parse(_salaryController.text));
                } else {
                  _agent.updateEmployee(employee.id, _nameController.text, int.parse(_ageController.text), double.parse(_salaryController.text));
                }
                Navigator.pop(context);
              },
              child: Text(employee == null ? 'Crear' : 'Actualizar'),
            )
          ],
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Barbero CRUD - Empleados')),
      body: StreamBuilder<List<Employee>>(
        stream: _agent.employees,
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          return ListView.builder(
            itemCount: snapshot.data!.length,
            itemBuilder: (context, index) {
              Employee emp = snapshot.data![index];
              return ListTile(
                title: Text(emp.name),
                subtitle: Text('Edad: ${emp.age} - \$${emp.salary}'),
                trailing: Row(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    IconButton(icon: Icon(Icons.edit), onPressed: () => _showForm(context, employee: emp)),
                    IconButton(icon: Icon(Icons.delete, color: Colors.red), onPressed: () => _agent.deleteEmployee(emp.id)),
                  ],
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _showForm(context),
        child: Icon(Icons.add),
      ),
    );
  }
}
```

### Archivo Principal (`lib/main.dart`)
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Inicialización de Firebase
  runApp(MaterialApp(
    home: HomeScreen(),
    theme: ThemeData(primarySwatch: Colors.deepPurple),
  ));
}
```

---

## 5. Conclusión de la Práctica
Con esta estructura, los estudiantes aprenden que:
1.  **Antigravity** organiza la lógica: El `CrudAgent` es el responsable de los datos.
2.  **Firebase** es el motor: `Firestore` permite persistencia global.
3.  **Flutter** es la cara: La UI reacciona automáticamente a los cambios en la base de datos gracias al `StreamBuilder`.
