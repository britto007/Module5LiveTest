# GPA Calculator Builder (JavaFX + Scene Builder)

## Open in IntelliJ
1) **File → Open…** → choose this folder.
2) Ensure JDK 17 or 21 is configured (File → Project Structure → SDK).
3) Create a **Run Configuration** (Application):
   - Main class: `gpaapp.Main`
   - VM options (adjust JavaFX path):
     ```
     --module-path "C:\javafx-sdk-21\lib" --add-modules javafx.controls,javafx.fxml
     ```
4) Run ▶

## Edit FXML in Scene Builder
Right-click any `.fxml` → Open in Scene Builder.

## Notes
- `REQUIRED_CREDITS` in `CourseEntryController` is set to 15. Change if needed.
- No database, no persistence. Everything is in-memory for simplicity.
