# RepeatButton themes

Place the PNG files in the same Wiki/asset directory used by the table below.

| Preview | Theme | Usage |
|---|---|---|
| ![FilledRepeatButton](https://github.com/user-attachments/assets/2289a1cf-6706-4873-84ef-3a25f5198681) | `FilledRepeatButton` | `<RepeatButton Theme="{StaticResource FilledRepeatButton}">RepeatButton</RepeatButton>` |
| ![ElevatedRepeatButton](https://github.com/user-attachments/assets/56e59e81-0135-4a11-9efe-1510862344eb) | `ElevatedRepeatButton` | `<RepeatButton Theme="{StaticResource ElevatedRepeatButton}">RepeatButton</RepeatButton>` |
| ![FilledTonalRepeatButton](https://github.com/user-attachments/assets/06d40282-d800-4e3c-b23d-f12b34e5d0db) | `FilledTonalRepeatButton` | `<RepeatButton Theme="{StaticResource FilledTonalRepeatButton}">RepeatButton</RepeatButton>` |
| ![OutlinedRepeatButton](https://github.com/user-attachments/assets/1a2214b0-7920-4957-af93-2f55f8a18729) | `OutlinedRepeatButton` | `<RepeatButton Theme="{StaticResource OutlinedRepeatButton}">RepeatButton</RepeatButton>` |
| ![TextRepeatButton](https://github.com/user-attachments/assets/55e327f7-3238-40f6-a2fa-373626ecbd9c) | `TextRepeatButton` | `<RepeatButton Theme="{StaticResource TextRepeatButton}">RepeatButton</RepeatButton>` |
| ![IconRepeatButton](https://github.com/user-attachments/assets/a5defae5-2585-40bc-b241-5c7e94d66834) | `IconRepeatButton` | `<RepeatButton Theme="{StaticResource IconRepeatButton}">...</RepeatButton>`

`IconRepeatButton` has FontSize = 24, Width, Height = 24 and no Background
### Default theme

Default theme for RepeatButton is `FilledRepeatButton`, so the following is equivalent:

```xml
<RepeatButton>RepeatButton</RepeatButton>
```

and

```xml

<RepeatButton Theme="{StaticResource FilledRepeatButton}">Button</RepeatButton>
```