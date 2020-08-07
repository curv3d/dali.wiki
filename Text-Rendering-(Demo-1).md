Text rendering for Demo 1. Goals:
* Truetype fonts (lines and quadratric Beziers), but not Type 1/Postscript fonts (cubic beziers)
* ASCII, but not the full complexity of Unicode font rendering
* Scaleable, from unreadably small, to huge, suitable for a Zoomable User Interface (ZUI).
  Large amounts of text can be rendered quickly.
  We can reproduce this: http://wdobbie.com/warandpeace/
* A fixed set of SDF operators that are useful with text.
  * `offset`: vary font weight from light to bold
  * `shell`: construct an outline font
  * affine transformations
  * fisheye lens transformation (might be useful for a ZUI)