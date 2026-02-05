**VitaClick - Historias de Usuario**

**📋 Descripción de la Aplicación**

VitaClick es una plataforma integral de gestión farmacoterapéutica que conecta a pacientes, médicos y farmacéuticos para garantizar la adherencia terapéutica, prevenir errores de medicación y optimizar la comunicación entre los diferentes actores del sistema sanitario.

**👥 Roles del Sistema**

**1. PACIENTE**
Usuario final que recibe tratamientos médicos, gestiona su medicación diaria, se comunica con profesionales sanitarios y mantiene un registro de su historial farmacológico.

**2. MÉDICO**
Profesional sanitario que prescribe tratamientos, supervisa la adherencia de sus pacientes, ajusta dosis según evolución clínica y mantiene comunicación directa con ellos.

**3. FARMACÉUTICO**
Profesional que dispensa medicamentos, verifica interacciones medicamentosas, gestiona el stock de cada paciente y alerta sobre necesidades de reposición.

**📦 RELEASE 1: Fundamentos del Sistema Multi-Rol**

HU 1.1: Sistema de Autenticación y Roles
Como usuario del sistema, necesito identificarme según mi rol (paciente, médico o farmacéutico) para acceder a las funcionalidades específicas de mi perfil y garantizar la seguridad de los datos.

HU 1.2: Gestión de Perfil del Paciente
Como paciente, necesito registrar mi información médica relevante (alergias, condiciones crónicas, edad, peso) para que los profesionales sanitarios puedan tomar decisiones informadas y prevenir reacciones adversas.

HU 1.3: Botón de Emergencia SOS
Como paciente, necesito un botón de emergencia visible y accesible en todo momento para contactar rápidamente con servicios de urgencias o un familiar asignado en caso de reacción adversa o emergencia médica.

HU 1.4: Persistencia de Datos Local
Como usuario del sistema, necesito que mis datos se guarden automáticamente en el navegador para no perder información al cerrar la aplicación y mantener mi trabajo entre sesiones.

**📦 RELEASE 2: Gestión de Medicación del Paciente**

HU 2.1: Visualización de Medicamentos por Turno
Como paciente, necesito ver mis medicamentos organizados por turnos (mañana, tarde, noche) para saber exactamente qué debo tomar en cada momento del día sin confusiones ni olvidos.

HU 2.2: Registro de Tomas Completadas
Como paciente, necesito marcar cada medicamento como "tomado" para llevar un control de mi adherencia y que mi médico pueda verificar que estoy cumpliendo el tratamiento correctamente.

HU 2.3: Alertas de Medicamentos Urgentes
Como paciente, necesito recibir alertas visuales cuando un medicamento esté próximo a su hora de toma o se haya retrasado para evitar olvidos que comprometan la efectividad del tratamiento.

HU 2.4: Gráfico de Adherencia Diaria
Como paciente, necesito visualizar mi porcentaje de adherencia diaria mediante un gráfico intuitivo para motivarme a completar todas mis tomas y ser consciente de mi cumplimiento terapéutico.

HU 2.5: Sistema de Racha de Días Completos
Como paciente, necesito ver cuántos días consecutivos he completado al 100% mi tratamiento para gamificar mi adherencia y motivarme a mantener la constancia.

HU 2.6: Buscador de Medicamentos
Como paciente con múltiples medicaciones, necesito un buscador para localizar rápidamente un medicamento específico sin tener que revisar todas las pestañas manualmente.

**📦 RELEASE 3: Prescripción Médica y Supervisión**

HU 3.1: Dashboard del Médico
Como médico, necesito un panel de control que me muestre todos mis pacientes activos con su estado de adherencia para identificar rápidamente quién necesita seguimiento o intervención.

HU 3.2: Prescripción de Tratamientos
Como médico, necesito poder prescribir nuevos tratamientos a mis pacientes especificando medicamento, dosis, frecuencia y duración para que el paciente reciba la información directamente en su aplicación.

HU 3.3: Visualización de Adherencia del Paciente
Como médico, necesito ver el historial detallado de adherencia de cada paciente (gráficos, calendario, estadísticas) para evaluar la efectividad del tratamiento y detectar patrones de incumplimiento.

HU 3.4: Ajuste y Modificación de Tratamientos
Como médico, necesito poder modificar las dosis, frecuencias o suspender tratamientos de mis pacientes cuando su evolución clínica lo requiera, notificando automáticamente al paciente y farmacéutico.

HU 3.5: Comunicación Médico-Paciente
Como médico, necesito enviar mensajes directos a mis pacientes para resolver dudas, solicitar información adicional o felicitarles por buena adherencia sin salir de la plataforma.

**📦 RELEASE 4: Gestión Farmacéutica y Stock**

HU 4.1: Dashboard del Farmacéutico
Como farmacéutico, necesito un panel que me muestre qué pacientes necesitarán reposición de medicamentos próximamente para contactarles proactivamente y garantizar continuidad del tratamiento.

HU 4.2: Control de Stock por Paciente
Como farmacéutico, necesito registrar cuántos envases de cada medicamento tiene cada paciente para calcular automáticamente cuándo necesitará reposición y evitar desabastecimientos.

HU 4.3: Verificación de Interacciones Medicamentosas
Como farmacéutico, necesito verificar automáticamente si los nuevos medicamentos prescritos a un paciente tienen interacciones peligrosas con su medicación actual para alertar al médico antes de la dispensación.

HU 4.4: Historial de Dispensaciones
Como farmacéutico, necesito mantener un registro de todas las dispensaciones realizadas a cada paciente con fechas y cantidades para cumplir con la normativa y detectar patrones de uso anormal.

HU 4.5: Comunicación Farmacéutico-Paciente
Como farmacéutico, necesito notificar a los pacientes cuando sus medicamentos estén disponibles para recoger o cuando necesiten renovar su receta para garantizar la continuidad del tratamiento.

**📦 RELEASE 5: Historial Médico y Reportes**

HU 5.1: Timeline de Historial Médico
Como paciente, necesito ver un historial cronológico de todos mis tratamientos, cambios de medicación y eventos médicos para tener un registro completo de mi evolución farmacoterapéutica.

HU 5.2: Información de Medicamentos (API CIMA)
Como paciente, necesito consultar información oficial de cada medicamento (prospecto, efectos secundarios, contraindicaciones) para estar informado sobre lo que estoy tomando.

HU 5.3: Mapa de Farmacias Cercanas
Como paciente, necesito localizar farmacias cercanas a mi ubicación actual con su información de contacto y cómo llegar para obtener mis medicamentos cuando los necesite.

HU 5.4: Estadísticas Globales del Paciente
Como paciente, necesito ver estadísticas generales de mi adherencia (medicinas activas, tomas diarias totales, racha histórica máxima) para evaluar mi evolución a largo plazo.

HU 5.5: Consejos de Salud Dinámicos
Como paciente, necesito recibir consejos de salud relacionados con la correcta toma de medicamentos para mejorar mis hábitos y conocimientos sobre farmacoterapia.