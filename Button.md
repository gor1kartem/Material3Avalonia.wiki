# Button themes

Place the PNG files in the same Wiki/asset directory used by the table below.

| Preview | Theme | Usage |
|---|---|---|
| ![FilledButton](https://github.com/user-attachments/assets/2289a1cf-6706-4873-84ef-3a25f5198681) | `FilledButton` | `<Button Theme="{StaticResource FilledButton}">Button</Button>` |
| ![ElevatedButton](https://github.com/user-attachments/assets/56e59e81-0135-4a11-9efe-1510862344eb) | `ElevatedButton` | `<Button Theme="{StaticResource ElevatedButton}">Button</Button>` |
| ![FilledTonalButton](https://github.com/user-attachments/assets/06d40282-d800-4e3c-b23d-f12b34e5d0db) | `FilledTonalButton` | `<Button Theme="{StaticResource FilledTonalButton}">Button</Button>` |
| ![OutlinedButton](https://github.com/user-attachments/assets/1a2214b0-7920-4957-af93-2f55f8a18729) | `OutlinedButton` | `<Button Theme="{StaticResource OutlinedButton}">Button</Button>` |
| ![TextButton](https://github.com/user-attachments/assets/55e327f7-3238-40f6-a2fa-373626ecbd9c) | `TextButton` | `<Button Theme="{StaticResource TextButton}">Button</Button>` |
| ![IconButton](https://github.com/user-attachments/assets/a5defae5-2585-40bc-b241-5c7e94d66834) | `IconButton` | `<Button Theme="{StaticResource IconButton}">...</Button>`

`IconButton` has FontSize = 24, Width, Height = 24 and no Background
### Default theme

Default theme for button is Filled Button is `FilledButton`, so the following is equivalent:

```xml
<Button>Button</Button>
```

and

```xml

<Button Theme="{StaticResource FilledButton}">Button</Button>
```
![alt](url)