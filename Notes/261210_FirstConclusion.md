## 总结
- 朴素的方法（qwen lora、singVL lora）能达到SOTA附近的水平（根据Q-insight中的数据）
- LoRA似乎降低了在AIGC、合成数据集上的泛化能力，并且也降低了概率校准（而且是不断降低）





## 思考
- 数据集
    - 自然：KonIQ, LIVE-WILD， SPAQ
    - 合成：KADID, TID2013, CSIQ
        平均水平略低于自然图像
    - AIGC：AGIQA, 
    - 复原与GAN伪影：PIPAL
        泛化到这上面有点难？平均水平确实都蛮低的，但是Q-insight也达到了SOTA
    标签里除了分数还有个方差来着
- SingVL
    - 基于*Qwen3.5*
    - 严格因果注意力->*全输入双向注意力*
        - 关闭*KV Cache*（关闭因果的后果，后面会影响前面）
    - 输出方式
        - 单次前向推理，不输出token，固定输出空`<think>
        - 取最后一个隐状态（末位token）的256个*候选logits*做softmax
    - 三原语：choice, noul, score
    - 用于单步决策后训练：
        - 关闭*eos_loss*
- 关于AUROC，模型在不同分数的方差偏差、偶然与认知不确定度的偏差、
- DeQA的高斯软标签
## 琐碎思考
- 27B要用多少？选择哪个规模做实验？
- SingVL是否有见过IQA训练集而造成标签泄露的可能？
- 我是否用Qwen来做底座比较好？
    基于一部分SingVL的方法来改Qwen，从Qwen训起
    
## 方向
- **共享视觉前缀 + 局部双向并行的“统一多原语 IQA 引擎”**
    - IQA需要多题，关闭KVCache会成倍增长
- 利用校准实现双系统路由（真的要做吗？我们的方法真的有RLCD的效果吗？）
- 以同样为单token的Q-align为基线吗？
    - Q-align除了Koniq较高，其他的都较低，看起来泛化性能较差
    - jev的选项可变优势
    - jev的校准优势，做路由（如果能实现校准优势）
    - 人同样用3090，跑出来是100ms
- 精度优化
    - 加上visua trainable的训练，Max_pixels调到KonIQ的786432
    - KL锚定
    - `Qwen-Audio-3.1-Jev-Tiny-NISQA-Live`和model soup？
    - Loss增加：
        - DeQA-Score 用的 Fidelity Loss、Differentiable PLCC Loss 或 Pairwise Rank Loss
        - 
    - 路由
- 校准度优化
    - SFT也能实现高校准？
    - 低成本方案：
        - KL锚定
        - 事后修正温度
        - 显式NOUL预测置信度
    - Qwen-Audio-Jev的第二阶段校准奖励
- 延迟优化
    - 共享视觉前缀