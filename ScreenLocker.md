# Screen locker Manager
Предназначен для скрытия/блокировки сцены на момент загрузки/ожидания.

## Инстанцирование Менеджера в сцене
Библиотека содержит базовый абстрактный класс `ScreenLockerManagerBase`. Для добавления менеджера в проект необходимо породить от него локальный класс Менеджера, который уже может содержать особенности реализации:
```c#
public class ScreenLockerManager : ScreenLockerManagerBase
{
	protected override bool ManagerDontDestroyOnLoad => false;

	protected override void InitManager(Canvas canvas, CanvasScaler canvasScaler, GraphicRaycaster graphicRaycaster)
	{
		canvas.renderMode = RenderMode.ScreenSpaceOverlay;
		canvas.sortingOrder = 10000;

		canvasScaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
		canvasScaler.referenceResolution = new Vector2(2048, 1536);
		canvasScaler.screenMatchMode = CanvasScaler.ScreenMatchMode.MatchWidthOrHeight;
		canvasScaler.matchWidthOrHeight = 1;

		graphicRaycaster.blockingObjects = GraphicRaycaster.BlockingObjects.All;
	}

	protected override void InitLocker(IScreenLocker locker)
	{
	}
}
```
Далее следует создать префаб, содержащий в себе `ScreenLockerManager`, и поместить его в папку __Resources__. Этот префаб будет содержать в себе ссылки на префабы окон, зарегистрированных в Менеджере. Также, для упрощения доступа, предусмотрен скрипт, вызываемый из Unity как __Tools->Game Settings->Screen Locker Manager__, позволяющий сразу увидеть префаб `ScreenLockerManager` в Инспекторе.

Способ инстанцирования префаба Менеджера в проекте зависит от конкретной реализации. Ниже приведен пример биндинга префаба в Zenject контекст проекта:
```c#
public override void InstallBindings()
{
	Container.Bind<IScreenLockerManager>().FromComponentInNewPrefabResource(@"ScreenLocker").AsSingle();
}
```

Все экраны-блокировщики должны быть унаследованы от `ScreenLocker<T>` и добавлены в список блокировщиков Менеджера.
```c#
public abstract class CommonScreenLockerBase : ScreenLocker<CommonScreenLockerBase>
{
...
}
```

Для корректной работы менеджера для всех экранов-блокировщиков должно быть определено поле `LockerType`, возвращающее тип блокировки, за который отвечает данный блокировщик. Список блокировщиков не должен содержать более одного экрана-блокировщика для одного и того же типа блокировки.
