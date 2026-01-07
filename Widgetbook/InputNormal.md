# Input Normal

**ID:** `InputNormal`

**Widgetbook path:** `Atoms/Inputs/InputNormal`

**Live:** https://doanduccuong.github.io/widget_book_demo/

## Parameters Used
- size: InputSize
- hintText: String?
- labelText: String?
- errorText: String?
- obscureText: bool
- prefixIcon: Widget?
- suffixIcon: Widget?
- textInputAction: TextInputAction?
- onChanged: void Function(String)?
- onFieldSubmitted: void Function(String)?
- focusNode: FocusNode?
- style: TextStyle?
- initialValue: String?
- maxLength: int?
- inputFormatters: List<TextInputFormatter>?
- controller: TextEditingController?
- keyboardType: TextInputType?
- enabled: bool?
- activeCounter: bool
- isLocked: bool

## Screenshots
<img width="383" height="914" alt="Screenshot 2025-12-30 at 16 03 33" src="https://github.com/user-attachments/assets/1f227670-e5f6-4b5a-984d-09426df98b8e" />

## Version log
- 2026-01-07 — Add `isLocked` support, refactor sizing to S/M/L tokens, and update Widgetbook knobs/use-cases. — [PR #5](https://github.com/doanduccuong/widget_book_demo/pull/5)
