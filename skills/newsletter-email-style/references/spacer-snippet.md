# Spacer pattern (Python builder sketch)

```python
FONT = "font-family: Georgia, 'Times New Roman', serif;"
P_STYLE = f"margin:0; {FONT} font-size:16px; line-height:1.7; color:#2b2318;"
SPACER = '<p style="margin:0; font-size:16px; line-height:1.7;">&nbsp;</p>'

blocks = [f'<p style="{P_STYLE}">{text}</p>' for text in paragraphs]
body_html = SPACER.join(blocks)
```

Block order for a weekly email: greeting -> one-line lead-in -> main reflection paragraphs -> This Week callout -> scripture reference line -> sign-off -> spacer -> footer. Every join is a spacer, never margin. Bulleted checklists may use `margin:0 0 16px` on `<li>` (works) with a CSS-free checkmark span.
