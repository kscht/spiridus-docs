<!-- Собрано автоматически из документов-примеров Spiridus — правки в основном репозитории Spiridus. -->

<!-- раздел: 3D | теги: freecad, cad, деталь, stl, step, скругление, фаска, кронштейн, фланец, mcp -->
# Детали из FreeCAD

Модели собраны сценарием FreeCAD 1.1 в песочнице на сервере через MCP-инструмент `cad_run`. Он возвращает STL для просмотра, STEP для CAD и сводку: объём, габариты, валидность. В документ модель попадает одной строкой `artifact:<id>/model.stl`.

В отличие от OpenSCAD, FreeCAD строит точную геометрию (BREP): скругления и фаски на рёбрах, вращение профиля, честный STEP.

## Уголок-кронштейн

40 × 30 × 30 мм, толщина 4 мм. Внутренний угол скруглён R5, верх стенки — фаска 1 мм, в полке и в стенке по два отверстия Ø5,5 под M5. Объём — 8752 мм³.

```stl
file: artifact:bb67740fd6a361c6/model.stl
```

Строка `build:` записывает сборку песочницы, в которой модель посчитана; под моделью — чем посчитано (см. справку «Сборки песочниц»).

```python
import FreeCAD as App, Part
# уголок-кронштейн 40×30×30, толщина 4, скругление внутреннего угла R5,
# фаска 1 по верху стенки, по два отверстия Ø5,5 под M5 в полке и в стенке
near = lambda a, b: abs(a - b) < 1e-6
body = Part.makeBox(40, 30, 4).fuse(Part.makeBox(40, 4, 30)).removeSplitter()
inner = [e for e in body.Edges if all(near(v, 4) for v in (e.BoundBox.YMin, e.BoundBox.YMax, e.BoundBox.ZMin, e.BoundBox.ZMax))]
assert len(inner) == 1, len(inner)
body = body.makeFillet(5, inner)
top = [e for e in body.Edges if near(e.BoundBox.ZMin, 30) and near(e.BoundBox.ZMax, 30)]
body = body.makeChamfer(1, top)
for x in (10, 30):
    body = body.cut(Part.makeCylinder(2.75, 10, App.Vector(x, 19, -1)))
    body = body.cut(Part.makeCylinder(2.75, 10, App.Vector(x, -1, 19), App.Vector(0, 1, 0)))
assert body.isValid()
Part.show(body, "Bracket")
```

## Фланец

Профиль вращается вокруг оси: диск Ø60 × 6 со ступицей Ø30 × 16, отверстие под вал Ø12, шесть отверстий Ø6 по окружности Ø46, скругление R2 у ступицы. Объём — 21 289 мм³.

```stl
artifact:8d2da09aed8809c6/model.stl
```

```python
import FreeCAD as App, Part, math
# фланец: профиль вращается вокруг оси Z — диск Ø60×6 со ступицей Ø30×16,
# отверстие под вал Ø12, шесть отверстий Ø6 по окружности Ø46, скругление R2 у ступицы
V = App.Vector
pts = [V(6, 0, 0), V(30, 0, 0), V(30, 0, 6), V(15, 0, 6), V(15, 0, 16), V(6, 0, 16), V(6, 0, 0)]
body = Part.Face(Part.makePolygon(pts)).revolve(V(0, 0, 0), V(0, 0, 1), 360)
body = Part.Solid(body) if body.ShapeType != "Solid" else body
near = lambda a, b: abs(a - b) < 1e-6
root = [e for e in body.Edges if near(e.BoundBox.ZMin, 6) and near(e.BoundBox.ZMax, 6) and near(e.BoundBox.XMax, 15)]
body = body.makeFillet(2, root)
for k in range(6):
    a = math.radians(60 * k)
    body = body.cut(Part.makeCylinder(3, 10, V(23 * math.cos(a), 23 * math.sin(a), -2)))
assert body.isValid()
Part.show(body, "Flange")
```

## Фланец с изменяемыми параметрами

Этот сценарий передайте в `cad_run`: helper `param(name, value, *, min=None, max=None, step=None, note="")`
создаёт ячейки `Params` с псевдонимами и возвращает ссылки для `setExpression`.
Повторное имя обновляет ячейку, пояснение и диапазон. Диск Ø60 × 6 мм имеет отверстие
под вал Ø12 и четыре крепёжных отверстия Ø6 на окружности Ø46.

```python
import FreeCAD as App

doc = App.newDocument("Flange")
radius = param("radius", "30 mm", note="наружный радиус")
thickness = param("thickness", "6 mm", note="толщина фланца")
bore = param("bore", "6 mm", note="радиус отверстия под вал")
bolt = param("bolt", "3 mm", note="радиус крепёжных отверстий")
pitch = param("pitch", "23 mm", note="радиус окружности крепежа")

disk = doc.addObject("Part::Cylinder", "Disk")
disk.setExpression("Radius", radius)
disk.setExpression("Height", thickness)
result = disk
# Центральное отверстие и четыре крепёжных: координаты тоже зависят от Params.
for name, r, x, y in [
    ("Bore", bore, "0 mm", "0 mm"),
    ("East", bolt, pitch, "0 mm"),
    ("West", bolt, "-" + pitch, "0 mm"),
    ("North", bolt, "0 mm", pitch),
    ("South", bolt, "0 mm", "-" + pitch),
]:
    hole = doc.addObject("Part::Cylinder", name)
    hole.setExpression("Radius", r)
    hole.setExpression("Height", thickness + " + 2 mm")
    hole.Placement.Base.z = -1
    hole.setExpression(".Placement.Base.x", x)
    hole.setExpression(".Placement.Base.y", y)
    cut = doc.addObject("Part::Cut", "Cut" + name)
    cut.Base = result
    cut.Tool = hole
    result = cut

doc.recompute()
assert result.Shape.isValid()
```

В документ вставьте готовый `block` из ответа `cad_run`: в нём будут поля параметров.
`cad_recompute` с `model` из того же ответа и `params: {"thickness": "8 mm"}` пересчитает
дерево FreeCAD без повторного запуска сценария. Выражения сохраняют связи размеров с ячейками.
Для чтения текущего значения: `doc.recompute()`, затем `doc.getObject("Params").thickness`.
`getContents("B2")` может вернуть `"=6 mm"`: это исходная запись, не готовый аргумент
для `App.Units.Quantity()`. Полное описание helper — в справке `render_block_docs freecad`.

## Цилиндр с пазом

Самый первый результат `cad_run`: цилиндр R10 × 30 минус брусок 8 × 8 × 40.

```stl
artifact:08e4d5eeee8e3c5d/model.stl
```

## Соответствие сборки

Если в блоке записана одна сборка, а результат посчитан в другой, блок предупреждает. После пересчёта указывайте сборку из ответа `cad_run`, как в этом согласованном блоке:

```stl
file: artifact:bb67740fd6a361c6/model.stl
```

## Доработка модели сценарием FreeCAD

Пример нового языка до первого расчёта: редактор и переносимый макрос доступны сразу,
готовую модель добавляет автор после `cad_run`. Страница сама Python не исполняет.

```freecad-script
# build: freecad-1.1.4-script-r1
box = App.ActiveDocument.addObject("Part::Box", "Box")
box.Length = 20
box.Width = 10
box.Height = 5
print("Первый шаг:", box.Name)
```

Для первого шага передайте этот Python как `code` в `cad_run`; вставьте возвращённый
`block` с сохранённым результатом. Для второго вызовите `cad_run` с `model`, равным
`artifact:<id первого шага>/model.FCStd`, той же сборкой и кодом:

```text
box = App.ActiveDocument.getObject("Box")
box.Height = 12
print("Второй шаг:", box.Height)
```

Первый результат — 20×10×5 мм, объём 1000 мм³; второй — 20×10×12 мм, объём 2400 мм³.
Второй возвращённый `freecad-script` хранит входной FCStd отдельно от результата.
Вместо первого результата можно передать свой FCStd из `files_upload` (до 32 МиБ).
Скачайте `macro.FCMacro` и проверьте его на исходном документе настольного FreeCAD.

Правка кода читателем на `/p/` доступна только при разрешении установки. Готовый
результат читается без расчёта; проба приватная и не изменяет статью.
