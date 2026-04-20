# WinForms: DPI Aware Image Collection - Example

The Syncfusion ImageListAdv component provides support for assigning images for different DPI scaling values at design time. This helps a WinForms application automatically switch to the most appropriate image when it runs on machines with different display scaling settings.

This sample demonstrates how DPI-specific images can be managed through the ImageListAdv component and used in a Ribbon-based interface. Default images are stored in the standard image collection, while alternative images for higher DPI values are mapped through DPI-aware image settings. When the application is displayed on a monitor with a different DPI scale, the matching image is selected automatically instead of stretching the default image.

In this example, the Syncfusion Ribbon control is used as the visual model to illustrate the image mapping behavior. This approach is useful for building WinForms applications that need sharp icons across 100%, 125%, 150%, and higher DPI environments, while keeping the user interface consistent and visually accurate.
