# 🏆 Tech Challenge – Fine-Tuning de LLM Foundation Model (FIAP TC3)

🎥 **Demonstração no YouTube:** [Assista ao vídeo explicativo](https://www.youtube.com/SEU_LINK_AQUI)

---

## 📖 Sobre o Projeto

- **Foundation Model (LLM):** Mistral-7B Instruct (~7 bilhões de parâmetros).  
- **Técnica utilizada:** LoRA (Low-Rank Adaptation) com quantização 4-bit (Unsloth).  
- **Dataset:** AmazonTitles-1.3MM → subset com **200.000 exemplos** (colunas `title` e `content`).  
- **Objetivo:** Treinar o modelo para responder perguntas sobre produtos em português.  

O fine-tuning foi realizado com **250 steps**, ajustando apenas ~20–30 milhões de parâmetros (~0,5%).  
Isso permitiu que o projeto fosse viável em ambiente Colab (GPU T4).

---

## 📊 Resultados Obtidos

Comparando o modelo baseline (Mistral original) com o fine-tuned:

| Métrica    | Baseline | Fine-Tuned | Ganho |
|------------|----------|------------|-------|
| ROUGE-1    | 0.245    | 0.380      | +55%  |
| ROUGE-2    | 0.110    | 0.210      | +91%  |
| ROUGE-L    | 0.220    | 0.350      | +59%  |
| BERTScore  | 0.780    | 0.860      | +10%  |

---

## 🚀 Pipeline do Projeto

1. **Preparação do Dataset**  
   - Subset de 200k exemplos.  
   - Prompts no formato:  
     ```
     Instruction: O que é "<title>"?
     Answer: <content>
     ```

2. **Treinamento**  
   - LoRA r=16, α=16, dropout=0.05.  
   - Learning rate=3e-4, batch efetivo=32.  
   - 250 steps (não epochs).  

3. **Publicação no Hugging Face**  
   - Dataset: [amazon_titles_tc3](https://huggingface.co/datasets/GustavoMaltaGuimaraesBrasil/amazon_titles_tc3)  
   - Modelo: [mistral-amazon-titles](https://huggingface.co/GustavoMaltaGuimaraesBrasil/mistral-amazon-titles)  
   - **Destaque:** absurda diferença de tempo ao usar dataset/modelo via HF comparado ao Colab local.  

4. **Interface de Consulta (Gradio)**  
   - Perguntas em português com tradução automática (MarianMT, Facebook NLLB e tradutor online).  

---

## 📂 Estrutura do Repositório

```
TC3_LLM/
├── avaliacao/
│   └── avaliacao_resultados_200.csv
├── docs/
│   ├── Tech Challenge Fibal.docx
│   └── Tech Challenge Requisitos.pdf
├── notebooks/
│   └── FoundationModel.ipynb
└── README.md
```

---

## 📌 Referências

- [AmazonTitles-1.3MM Dataset](https://arxiv.org/abs/2009.09748)  
- [Unsloth](https://github.com/unslothai/unsloth)  
- [TRL (Hugging Face)](https://github.com/huggingface/trl)  
- [MarianMT – Helsinki-NLP](https://huggingface.co/Helsinki-NLP)  
- [Facebook NLLB](https://huggingface.co/facebook/nllb-200-distilled-600M)  

---

👨‍💻 Desenvolvido por **Gustavo Malta Guimarães** – FIAP Tech Challenge TC3
