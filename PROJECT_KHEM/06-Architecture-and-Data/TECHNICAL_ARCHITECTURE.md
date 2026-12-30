# المعمارية التقنية والبيانات – TECHNICAL ARCHITECTURE

## التقنية
- Godot Engine 4.x للمحرك.
- GDScript كبداية.
- Blender للنمذجة ثلاثية الأبعاد.
- Krita للرسوم والخامات ثنائية الأبعاد.
- Git/GitHub للتحكم في الإصدارات.

## مبدأ الفصل
- Simulation: حساب الاقتصاد والإنتاج والسكان والقتال والتقدم.
- Presentation/Rendering: عرض العالم والمباني والمؤثرات والواجهة.
- البيانات: الموارد والمباني والوصفات والوحدات والصعوبة والمهام في JSON أو Resources.

## هيكل تقني مقترح عند بدء مشروع Godot
```text
PROJECT_KHEM/
  project.godot
  scenes/
    world/
    buildings/
    ui/
  scripts/
    simulation/
    world/
    presentation/
    combat/
    factions/
    missions/
    progression/
  data/
    resources.json
    buildings.json
    production.json
    population.json
    weapons.json
    units.json
    heroes.json
    missions.json
    chests.json
    difficulties.json
  assets/
    models/
    textures/
    materials/
    audio/
  docs/
```

## أنظمة/مديرون مقترحون
EconomyManager، PopulationManager، ProductionManager، TimeManager، GridManager، BuildingPlacer، ArmyManager، CombatManager، MissionManager، FactionManager، IntegrationManager.

## قواعد البيانات
- استخدم معرفات ثابتة `id` لكل مورد ومبنى ووحدة وفصيل ومهمة.
- تحقق من صحة ملفات JSON عند التحميل.
- لا تكرر القيم في أكثر من مكان دون مرجع واضح.
- افصل بيانات التوازن عن منطق المحاكاة.
