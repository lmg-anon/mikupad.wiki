Mikupad allows you to seamlessly use models to generate text that connects a preceding part (prefix) and a following part (suffix).

<img width="916" height="167" alt="image" src="https://github.com/user-attachments/assets/3f1a7386-e267-4e0e-a290-5f14fa343693" />

*   **Usage:**
    1.  Ensure your selected **Instruct Template** has a FIM template defined (e.g., `[SUFFIX]{suffix}[PREFIX]{prefix}`).
    2.  Place the `{fill}` placeholder in your prompt where you want the text to be inserted.
    3.  When you press **Predict**, the model will generate text to bridge the gap.
*   **Alternative:** If no FIM template is available, you can use `{predict}`. The model will generate from that point, but it will not be aware of the text that comes after the placeholder.