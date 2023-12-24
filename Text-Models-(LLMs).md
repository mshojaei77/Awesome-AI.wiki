# Text Models (LLMs)

Text models, also known as large language models (LLMs), are deep neural networks that can understand, learn, summarize, translate, predict, and generate natural language and other content based on massive amounts of text data. Text models have become increasingly powerful and versatile in recent years, thanks to advances in architecture, data, and computation.

Some of the most prominent text models are based on the Transformer architecture, which uses self-attention mechanisms to process long sequences of tokens efficiently and effectively. Transformer-based models can be pre-trained on large corpora of unlabeled text, and then fine-tuned or adapted for specific downstream tasks, such as natural language understanding, natural language generation, question answering, text summarization, and more.

There are many text models available today, each with different characteristics, capabilities, and applications. Some of them are open-source and free for research and commercial use, while others are proprietary and require a license or an API key to access. Some of them are specialized for certain domains or languages, while others are general-purpose and multilingual. Some of them are trained on high-quality data, while others are trained on mixed-quality or noisy data. Some of them are optimized for speed and efficiency, while others are optimized for accuracy and performance.

The following is a brief overview of some of the text models that exist today, grouped by their source and license. This is not a comprehensive list, and new models are constantly being developed and released.

## Open-source and free text models

These are text models that are released under an open-source license, such as Apache 2.0, MIT, or CC BY-NC, and are free for research and commercial use. They are usually hosted on platforms such as Hugging Face, GitHub, or Google Cloud, and can be downloaded or accessed via APIs.

### LLaMA-2

LLaMA-2 is a family of state-of-the-art open-access large language models released by Meta in July 2023. LLaMA-2 is based on the GPT-3 architecture, but with several improvements, such as sliding window attention, grouped query attention, and byte-fallback BPE tokenizer. LLaMA-2 is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media. LLaMA-2 is available in three sizes: 7B, 13B, and 70B parameters, and can be used for a wide range of natural language processing tasks, such as dialogue, reasoning, coding, proficiency, and knowledge tests. LLaMA-2 is released under the Apache 2.0 license.

### Mixtral 8x7B

Mixtral 8x7B is Mistral AI’s second large language model, released in December 2023. Mixtral 8x7B is a high-quality sparse mixture of experts model, with 8 experts per MLP, and a total of 85 billion parameters. Mixtral 8x7B outperforms LLaMA-2 70B on most benchmarks, with 6x faster inference. It is the strongest open-weight model with a permissive license and the best model overall regarding cost/performance trade-offs. Mixtral 8x7B is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media. Mixtral 8x7B is released under the Apache 2.0 license.

### CodeLlama

CodeLlama is a code-specialized version of LLaMA-2 that was created by further training LLaMA-2 on its code-specific datasets, sampling more data from that same dataset for longer. CodeLlama features enhanced coding capabilities, and can generate code and natural language about code, from both code and natural language prompts. It can also be used for code completion and debugging. It supports many of the most popular programming languages used today, including Python, C++, Java, PHP, Typescript (Javascript), C#, and Bash. CodeLlama is available in three sizes: 7B, 13B, and 34B parameters, and three flavours: base model, Python fine-tuned, and instruction tuned. CodeLlama is released under the Apache 2.0 license.

### Mistral

Mistral is Mistral AI’s first large language model, released in June 2023. Mistral is a decoder-only model, leveraging a sparse mixture-of-experts network. Mistral is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media. Mistral is available in one size: 7B parameters, and can be used for a wide range of natural language processing tasks, such as dialogue, reasoning, coding, proficiency, and knowledge tests. Mistral is released under the Apache 2.0 license.

### Falcon

Falcon is a large language model developed by Falcon AI, a startup founded by former Google and Facebook engineers. Falcon is based on the GPT-3 architecture, but with several enhancements, such as dynamic attention, adaptive softmax, and reversible layers. Falcon is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media. Falcon is available in one size: 7B parameters, and can be used for a wide range of natural language processing tasks, such as dialogue, reasoning, coding, proficiency, and knowledge tests. Falcon is released under the MIT license.

### openchat_3.5

openchat_3.5 is a collection of open-source language models, fine-tuned with C-RLFT, a strategy inspired by offline reinforcement learning. openchat_3.5 models learn from mixed-quality data without preference labels, delivering exceptional performance on par with ChatGPT, even with a 7B model. openchat_3.5 is based on LLaMA-2, and is available in one size: 7B parameters, and can be used for dialogue and chat applications. openchat_3.5 is released under the Apache 2.0 license.

### Vicuna

Vicuna is a large language model developed by Vicuna AI, a research lab affiliated with the University of Chile. Vicuna is based on the BERT architecture, but with several modifications, such as relative position embeddings, layer normalization, and masked language modeling. Vicuna is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media, with a focus on Spanish and other Latin American languages. Vicuna is available in one size: 7B parameters, and can be used for natural language understanding and generation tasks, such as text classification, sentiment analysis, named entity recognition, text summarization, and machine translation. Vicuna is released under the CC BY-NC 4.0 license.

### lzlv 70b

lzlv 70b is a large language model created by A Guy, an anonymous developer. lzlv 70b is a multi-model merge of several LLaMA-2 70B finetunes for roleplaying and creative work. The goal was to create a model that combines creativity with intelligence for an enhanced experience. lzlv 70b is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media, as well as additional data from fiction, fantasy, and erotica genres. lzlv 70b is available in one size: 70B parameters, and can be used for dialogue, storytelling, and entertainment applications. lzlv 70b is released under the CC BY-NC 2.0 license.

### ReMM SLERP

ReMM SLERP is a large language model created by Undi95, an independent researcher. ReMM SLERP is based on LLaMA-2, but with several improvements, such as SLERP interpolation, layer normalization, and entropy regularization. ReMM SLERP is trained on 500 billion tokens of text from various sources, including Wikipedia, Common Crawl, books, news, and social media, as well as additional data from math, science, and philosophy domains. ReMM SLERP is available in one size: 13B parameters, and can be used for natural language processing tasks, such as dialogue, reasoning, coding, proficiency, and knowledge tests. ReMM SLERP is released under the CC BY-NC 4.0 license.

## Proprietary and licensed text models

These are text models that are owned and controlled by a company or an organization, and require a license or an API key to access. They are usually hosted on a cloud platform, and can be accessed via APIs or web interfaces.

# Large Language Models (LLMs)

## Claude v2.1
[Claude v2.1 is the latest model from Anthropic, available over API in their Console and powering their claude.ai chat experience](https://www.anthropic.com/index/claude-2-1)¹. It delivers advancements in key capabilities for enterprises, including an industry-leading 200K token context window, significant reductions in rates of model hallucination, system prompts, and a new beta feature: tool use¹.

## GPT-4
GPT-4 is a large multimodal model developed by OpenAI that accepts image and text inputs and emits text outputs¹³. It exhibits human-level performance on various professional and academic benchmarks¹³.

## GPT-3.5
GPT-3.5 is a fine-tuned version of the GPT3 model developed by OpenAI⁴. It offers developers the ability to customize models that perform better for their use cases and run these custom models at scale⁴.

## Claude Instant v[1](https://www.anthropic.com/index/claude-2-1)
Claude Instant v[1](https://www.anthropic.com/index/claude-2-1) is a faster, less expensive, and much faster option offered by Anthropic²⁵. It can handle a range of tasks including casual dialogue, text analysis, summarization, and document comprehension²⁵.

## PaLM 2
PaLM 2 is a next-generation large language model developed by Google²⁹. It builds on Google’s legacy of breakthrough research in machine learning and responsible AI²⁹.

## Cohere
Cohere is a Canadian multinational technology company focused on artificial intelligence for the enterprise, specializing in large language models. It helps enterprises build powerful, secure applications that search, understand meaning, and converse in text.

## Grok-1
Grok-1 is an autoregressive Transformer-based model pre-trained to perform next-token prediction¹⁶. It was then fine-tuned using extensive feedback from both humans and the early Grok-0 models.

## Gemini-Pro
Gemini-Pro is a part of Google's Gemini, their most capable and general model yet, with state-of-the-art performance across many leading benchmarks³³. Gemini-Pro is optimized for scaling across a wide range of tasks.

## Inflection-2
Inflection-2 is a state-of-the-art language model developed by Inflection AI. It demonstrates much improved factual knowledge, better stylistic control, and dramatically improved reasoning¹⁶.

