Dify 是一个开源的大语言模型（LLM）应用开发平台，它融合了后端即服务（Backend as Service）和LLMOps的理念，使开发者能够快速搭建生产级的生成式AI应用。
飞书多维表格（Base）是一款在线数据库，它不仅可以实现数据的存储、分析和可视化，还具有协作便捷、个性化定制、自动化和安全性等优势。
我遇到的场景是希望将 dify 输出的内容存到飞书多维表格，方便后续处理和查看。
但是 Dify 的文档写得非常的不清楚，我搜索没有找到特别好的文档，用这个文档记录下，方便后来的人。

## 飞书部分

1. 需要到开放平台创建企业自建应用 https://open.feishu.cn/app
2. 在应用管理给多维表格授权，发布应用

<img width="1262" alt="image" src="https://github.com/user-attachments/assets/dd63fa4c-43a0-4b30-91a3-2b66755f7875">

3. 在应用凭证记录 app id 和 App Secret
4. 新建一个多维表格，分享权限给企业编辑，类似的 URL 应该是 `https://yourname.feishu.cn/base/app_token?table=table_id`

## Dify 部分

1. 新建工作流类型的应用
<img width="723" alt="image" src="https://github.com/user-attachments/assets/414a0dfb-61c4-432c-9e99-61e9af860636">

2. 构建类似的工作流
<img width="1404" alt="image" src="https://github.com/user-attachments/assets/feac4421-0412-4848-b8d3-4cb43e6a8fa7">

3.第二个节点选择「获取飞书自建应用的 tenant_access_token」

<img width="423" alt="image" src="https://github.com/user-attachments/assets/32bbe9be-2372-4f98-a458-b42eb0b82524">

app_id，app_secret 填写飞书部分获取到的值。

4. 选择「代码执行」节点，类似类似的代码
```python
def main(content: str) -> dict:
    json_data = json.loads(content)
    tenant_access_token = json_data.get("tenant_access_token")
    
    return {
        "tenant_access_token": tenant_access_token,
    }
```
<img width="428" alt="image" src="https://github.com/user-attachments/assets/bcc5057d-ba9b-40d0-aebb-f3b71ef786d8"> 

变量选择 text 

<img width="419" alt="image" src="https://github.com/user-attachments/assets/6d64a564-e980-4909-bf41-c1fa41c139a2">

5. 下一步选择「在多维表格数据表中新增一条记录」

<img width="420" alt="image" src="https://github.com/user-attachments/assets/8ef373f4-c797-4b2f-a39f-69626c365f01">

6. 变量输入前面 python 处理好的 token，数据表的列字段内容填写类似下面的内容：
`{"文本": "多行文本内容"}`

<img width="434" alt="image" src="https://github.com/user-attachments/assets/0984b917-f3da-4eee-8b24-5f81f7d92f12">


