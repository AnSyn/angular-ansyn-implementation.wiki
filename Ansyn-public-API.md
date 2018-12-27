# Get Ansyn API service

import { AnsynApi } from '@ansyn/ansyn';

@Component({
...
})
export class AppComponent {
  constructor(protected ansynApi: AnsynApi) {
  }
}


# Ansyn API

Ansyn as component exposes the following methods:

## Layout

### changeMapLayout(layout: LayoutKey)
Controls the maps layout.

```typescript
export type LayoutKey = 'layout1' | 'layout2' | 'layout3' | 'layout4' | 'layout5' | 'layout6';

export const layoutOptions = new Map<LayoutKey, IMapsLayout>([
	['layout1', { id: 'layout1', mapsCount: 1 }],
	['layout2', { id: 'layout2', mapsCount: 2 }],
	['layout3', { id: 'layout3', mapsCount: 2 }],
	['layout4', { id: 'layout4', mapsCount: 3 }],
	['layout5', { id: 'layout5', mapsCount: 3 }],
	['layout6', { id: 'layout6', mapsCount: 4 }]
]);
```

## Shadow mouse
### onShadowMouseProduce$

Subscribes to shadow mouse location event updates.

Usage example:
```typescript
api.onShadowMouseProduce$.subscribe((coordinates) => console.log(coordinates))
```

Unsubscribes from shadow mouse location event updates.

### setOutSourceMouseShadow(coordinates: [number, number])

Sets a shadow mouse location in the component.

## Position

### goToPosition(position: Array<number>)

Active Map Receives a position in EPSG:4326 and flies to the given location.

### getMapPosition(): ICaseMapPosition 

get active map position in EPSG:4326.

Usage Example: 
```typescript

export interface ICaseMapPosition {
	projectedState?: ICaseMapProjectedState;
	extentPolygon?: GEOJSON.Polygon;
}

export interface ICaseMapProjectedState {
	projection: {
		code: string;
	};
	center?: [number, number];
	resolution?: number;
	rotation?: number
	zoom?: number;
}

```

### getActiveCenter$

register to active center changes

```typescript
api.onShadowMouseProduce$.subscribe((coordinates) => console.log(coordinates))
```

## Overlays display

### displayOverLay(overlay: IOverlay)

Displays an overlay on the active map.

### setOverlays(overlays: IOverlay[])

Sets overlays in the timeline.

```typescript
export interface IOverlay {
        id: string;
	sourceType?: string;
	footprint?: any;
	sensorType?: string;
	sensorName?: string;
	channel?: number;
	bestResolution?: number;
	cloudCoverage?: number;
	isStereo?: boolean;
	name: string;
	imageUrl?: string;
	baseImageUrl?: string;
	thumbnailUrl?: string;
	photoTime: string;
	date: Date;
	azimuth: number; // radians
	approximateTransform?: any;
	csmState?: string;
	isGeoRegistered: boolean;
	tag?: any; // original metadata
	projection?: string;
	token?: string;
	catalogID?: string,
}
```
## Annotations

### setAnnotations(featureCollection: FeatureCollection<any>)

Sets Anotations To all imagery maps

### deleteAllAnnotations()

Remove all anotations from imagery

## General

### destroy()

kills the map and dispose it's resources