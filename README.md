# deploy-GGUF-or-safetensors-model-on-Ollama
在OLlama部屬GGUF/safetensors模型

從模型來源網站下載必要資源(建議是全部)   
以下舉例是用[Llama3-TAIDE-LX-8B-Chat-Alpha1](https://huggingface.co/taide/Llama3-TAIDE-LX-8B-Chat-Alpha1)    

以上檔案全部下載   
下載完成後 新增一個資料夾保存這些資料   

建立Modelfile檔案 在同一個資料夾中   
檔案內文如下    
FROM .   
    
TEMPLATE """<|begin_of_sentence|>   
{{ if .System }}{{ .System }}{{ end }}   
{{ range .Messages }}   
  {{ if eq .Role "user" }}<|User|>{{ .Content }}   
  {{ else if eq .Role "assistant" }}<|Assistant|>{{ .Content }}<|end_of_sentence|>{{ end }}    
{{ end }}"""   

PARAMETER stop "<|end_of_sentence|>"     
PARAMETER num_ctx 4096     
PARAMETER temperature 0.7      
PARAMETER top_p 0.9      
PARAMETER repeat_penalty 1.1       

保存後關閉      
開啟CMD執行      
步驟可參考([Ollama 直接导入safetensors 模型 - sun8134 - 博客园](https://www.cnblogs.com/sun8134/p/18767028))       
ollama create <自行定義模型名稱> -f Modelfile        

等待一段時間 完成後可執行指令確認是否安裝          
ollama show <自行定義模型名稱>

啟動模型即可開始使用         
ollama run <自行定義模型名稱>  
