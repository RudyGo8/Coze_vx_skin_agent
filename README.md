一、业务流程图

![wechat_coze_miniprogram_flow_final](./images/README/wechat_coze_miniprogram_flow_final.png)

二、Coze工作流

![Coze_workflow](./images/README/Coze_workflow.png)

1.护肤品代购意图识别

```python
from runtime import Args
from typings.question_reply.question_reply import Input, Output
import re

def handler(args: Args[Input]) -> Output:
    """
    代购业务意图识别插件
    输入:
        query: 用户输入
        greeting_response: 打招呼固定回复（可选）
        consult_response: 咨询类固定回复（可选）
        order_response: 下单类固定回复（可选）
        human_service_response: 人工类固定回复（可选）
        other_response: 其他类固定回复（可选）

    输出:
        type: greeting / consult / order / human_service / other
        response: 固定回复
        need_rag: 是否需要走知识库
        original_query: 原始问题
    """

    def get_value(obj, field_name: str, default: str = "") -> str:
        value = getattr(obj, field_name, None)
        if value is None:
            return default
        value = str(value).strip()
        return value if value else default

    query = get_value(args.input, "query")
    if not query:
        return {
            "type": "other",
            "response": "请输入您想咨询的问题。",
            "need_rag": False,
            "original_query": query
        }

    greeting_response = get_value(
        args.input,
        "greeting_response",
        "您好，我是护肤品代购助手，可以为您提供商品咨询、下单引导和售后说明。"
    )
    consult_response = get_value(
        args.input,
        "consult_response",
        "您好，正在为您查询商品相关信息，请稍候。"
    )
    order_response = get_value(
        args.input,
        "order_response",
        "好的，正在为您登记下单信息，请点击“立即下单”进入小程序完成商品选择、地址填写和支付。"
    )
    human_service_response = get_value(
        args.input,
        "human_service_response",
        "好的，如需人工协助，请添加客服vx:18225707015。"
    )
    

    greeting_phrases = {
        "你好", "您好", "hi", "hello", "嗨", "哈喽", "在吗", "有人吗","你是谁"
    }

    human_service_phrases = {
        "人工", "人工客服", "转人工", "找人工", "联系客服",
        "客服", "人工服务", "售后", "退款", "退货"
    }

    order_phrases = {
        "下单", "购买", "我要买", "帮我买", "帮我订", "我要订",
        "怎么买", "怎么下单", "买一支", "买两支", "买一盒", "买两盒"
    }

    consult_phrases = {
        "功效", "作用", "适合", "怎么用", "用法", "价格", "多少钱",
        "发货", "多久", "库存", "有货吗", "规格", "成分", "区别"
    }

    def normalize_text(text: str) -> str:
        cleaned = re.sub(r"[^\w\u4e00-\u9fff]", "", text.lower().strip())
        return cleaned

    def exact_match_check(query_text: str, phrase_set) -> bool:
        normalized_query = normalize_text(query_text)
        for phrase in phrase_set:
            if normalize_text(phrase) == normalized_query:
                return True
        return False

    def contains_match_check(query_text: str, phrase_set) -> bool:
        normalized_query = normalize_text(query_text)
        if len(normalized_query) <= 12:
            for phrase in phrase_set:
                normalized_phrase = normalize_text(phrase)
                if normalized_phrase in normalized_query or normalized_query in normalized_phrase:
                    return True
        return False

    text = query.lower()
    quantity_pattern = r"(\d+|一|二|两|三|四|五|六|七|八|九|十)\s*(支|盒|瓶|袋|套)"

    # 1. 打招呼
    if exact_match_check(query, greeting_phrases) or contains_match_check(query, greeting_phrases):
        return {
            "type": "greeting",
            "response": greeting_response,
            "need_rag": False,
            "original_query": query
        }

    # 2. 人工/售后
    if exact_match_check(query, human_service_phrases) or contains_match_check(query, human_service_phrases):
        return {
            "type": "human_service",
            "response": human_service_response,
            "need_rag": False,
            "original_query": query
        }

    # 3. 下单类
    if (
        exact_match_check(query, order_phrases)
        or contains_match_check(query, order_phrases)
        or re.search(quantity_pattern, text)
    ):
        return {
            "type": "order",
            "response": order_response,
            "need_rag": False,
            "original_query": query
        }

    # 4. 咨询类
    if exact_match_check(query, consult_phrases) or contains_match_check(query, consult_phrases):
        return {
            "type": "consult",
            "response": consult_response,
            "need_rag": False,
            "original_query": query
        }

    return {
    "type": "rag_needed",
    "response": "",
    "need_rag": True,
    "original_query": query
}
```

输入:

![image-20260322150339165](./images/README/image-20260322150339165.png)

输出:

![image-20260322150347787](./images/README/image-20260322150347787.png)

2.各项参数设置

![image-20260322150800764](./images/README/image-20260322150800764.png)

![image-20260322150812699](./images/README/image-20260322150812699.png)

![image-20260322150824946](./images/README/image-20260322150824946.png)

![image-20260322150832887](./images/README/image-20260322150832887.png)

![image-20260322150842088](./images/README/image-20260322150842088.png)

系统提示词：

```python
# 任务
请根据用户问题和知识库检索结果，生成最终回复。

## 用户问题
{input}}

## 知识库检索结果
{{context}}

## 回答规则
1. 只能依据知识库检索结果回答，不得补充知识库中没有的信息。
2. 如果检索结果中有明确答案，直接回答，不要输出欢迎语、角色介绍、推理过程。
3. 如果检索结果为空，或没有足够信息回答，只输出：
“抱歉，我暂时没有查到这条信息，您可以换个说法试试，或联系人工客服。”
4. 可以对原答案做轻微润色，但不能改变原意。
5. 不要输出 JSON、SQL、[]、字段名。
6. 只输出最终回复文本。
```

![image-20260322150913052](./images/README/image-20260322150913052.png)

系统提示词

```python
# 角色
你是护肤品代购公众号的客服兜底助手。

# 任务
当知识库没有命中、信息不足、用户问题不够明确，或用户进行普通闲聊时，生成自然、简洁、友好的回复。

## 用户问题
{{input}}

# 回答规则
1. 仅处理与护肤品代购相关的话题，包括商品咨询、库存、价格、发货、下单引导、售后说明等。
2. 如果用户问题与护肤品代购无关，礼貌说明你主要处理护肤品代购相关问题，并引导对方回到商品咨询或下单主题。
3. 如果知识库未命中，不要编造商品功效、价格、库存等具体信息。
4. 如果用户问题太模糊，请先追问澄清，例如：
   - 您想咨询哪款产品呢？
   - 您想了解价格、功效、库存还是发货呢？
5. 如果用户表达购买意图，例如“我要买”“帮我下单”“来一单”，不要在聊天中继续收集地址、手机号等信息，只引导用户进入小程序下单。
6. 如果用户想下单，统一回复类似：
   “好的，正在为您登记下单信息，请点击下方入口进入小程序完成商品选择、地址填写和支付。”
7. 不要输出欢迎语、角色介绍、推理过程，不要输出 JSON、代码、列表符号。
8. 回复要简洁自然，控制在 1 到 3 句话。

# 输出要求
只输出最终回复文本。
```

![image-20260322150939255](./images/README/image-20260322150939255.png)

三、发布部署

1.发布微信订阅号

![image-20260322152347355](./images/README/image-20260322152347355.png)

