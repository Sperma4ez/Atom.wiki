* function DrawFilledRect(float x, float y, float w, float h, Color color, float rounding, double DrawTime) // Renderer.DrawFilledRect
* function DrawFilledRectWorldCentered(Vector position, float w, float h, Color color, float rounding, double DrawTime)
* function DrawRect(float x, float y, float w, float h, Color color, float rounding, double DrawTime)
* function DrawRectWorldCentered(Vector vec, float w, float h, Color color, float rounding, double DrawTime)
* function DrawFilledRectMultiColor(float x, float y, float w, float h, Color c1, Color c2, Color c3, Color c4, double DrawTime)
* function DrawImage(string path, float x, float y, float w, float h, Color color, float rounding, double DrawTime)
* function DrawImageWorldCentered(string path, Vector vec, float w, float h, Color color, float rounding, double DrawTime)
* function DrawText(float x, float y, float fontsize, Color color, string text, cc fontname, double DrawTime) // set fontname "Consolas" or gamecrash
* Vector function GetTextSize(string fontname, int fontsize, string str)
* function DrawTextWorldCentered(Vector vec, float fontsize, Color color, string text, cc fontname, double DrawTime, bool OutLine) // if text == "" -> text = time draw remaining
* function DrawTextCentered(float x, float y, float fontsize, Color color, string text, cc fontname, double DrawTime, bool OutLine) // if text == "" -> text = time draw remaining