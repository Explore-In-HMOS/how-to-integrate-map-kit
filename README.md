> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/how-to-integrate-map-kit/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# How to Integrate Map Kit

A HarmonyOS application demonstrating end-to-end Map Kit integration with MVVM architecture. Users can explore an interactive map with dynamic map type switching, animated camera movement, real-time tap coordinate display, and map screenshot capture. Built with ArkTS and ArkUI, the project showcases correct `MapComponent` initialization flow, `MapComponentController` lifecycle management, and `MapEventManager` event handling. The clean MVVM structure separates Map Kit API calls into a dedicated service layer, making it easy to extend with additional features like markers, route planning, or location tracking. Perfect for developers learning HarmonyOS Map Kit integration and reactive state management patterns.

# Preview

<div>
  <img src="screenshots/s1.png" width="25%">
  <img src="screenshots/s2.png" width="25%">
  <img src="screenshots/s3.png" width="25%">
</div>

# Use Cases

- End-to-end Map Kit initialization and lifecycle management
- Dynamic map type switching (Standard / Terrain)
- Animated camera movement to predefined locations
- Real-time tap coordinate feedback via `MapEventManager`
- In-memory map screenshot capture and preview
- Error state handling with retry mechanism
- MVVM architecture with `@Observed` and `@State` decorators

# Tech Stack

- **Languages:** ArkTS, ArkUI
- **Frameworks:** HarmonyOS SDK 6.0.1(21)
- **Tools:** DevEco Studio 6.0.1
- **Libraries:**
  - `@kit.MapKit`
  - `@kit.BasicServicesKit`
  - `@kit.ImageKit`

# Directory Structure

```
└── entry/src/main/ets/
├── model/
│   └── MapState.ets
├── service/
│   └── MapService.ets
├── viewmodel/
│   └── MapViewModel.ets
└── pages/
└── MapPage.ets
```

# Constraints and Restrictions

### Supported Devices

- Huawei Watch (HarmonyOS wearables)

***Notes***

- Map Kit requires a valid AppGallery Connect project with Map Kit enabled and a matching signing certificate fingerprint registered in the console.

# License

How to Integrate Map Kit is distributed under the terms of the MIT License.

See the [LICENSE](LICENSE) file for more information.