# mi-ejercicio-01
name: Generar imagen

on:
  workflow_dispatch: {}        # permite ejecutar manualmente desde Actions
  workflow_call: {}

jobs:
  generate:
    runs-on: ubuntu-latest
    permissions:
      contents: write          # permite commitear cambios
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi

      - name: Run generator
        env:
          HF_TOKEN: ${{ secrets.HF_TOKEN }}   # si necesitas token de Hugging Face
        run: |
          mkdir -p outputs
          # Ajusta la ruta a tu script y los parámetros
          python scripts/generate_image.py --prompt "A scenic futuristic landscape at sunset" --out outputs/generated.png --seed 42 --steps 25

      - name: Commit generated image
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add outputs/generated.png || true
          git commit -m "Auto-generate image [ci skip]" || echo "No hay cambios para commitear"
          git push
