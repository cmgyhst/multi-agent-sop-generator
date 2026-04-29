import os
import time
from openai import OpenAI

# 请在此处替换为你的 API Key，建议通过环境变量加载
client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY", "your-api-key-here"))

class SOPAgent:
    def __init__(self, name, role_prompt, model="gpt-4o"):
        self.name = name
        self.role_prompt = role_prompt
        self.model = model
        self.message_history = [{"role": "system", "content": self.role_prompt}]

    def generate_response(self, user_input):
        self.message_history.append({"role": "user", "content": user_input})
        
        print(f"\n[{self.name}] 正在思考...")
        response = client.chat.completions.create(
            model=self.model,
            messages=self.message_history,
            temperature=0.3 # 降低随机性，保证严谨度
        )
        
        reply = response.choices[0].message.content
        self.message_history.append({"role": "assistant", "content": reply})
        return reply

def run_sop_multi_agent_system(device_info, max_iterations=3):
    """运行多 Agent 协作流程"""
    
    # 初始化起草 Agent
    writer_prompt = """
    你是一位资深的电气与医疗设备测试工程师。你的任务是根据用户提供的设备信息，编写结构严谨的 SOP 初稿。
    SOP 必须包含：1. 目的与适用范围；2. 安全警告；3. 准备工作；4. 详细操作步骤；5. 维护与关机。
    语言要求：专业、简洁、指令明确。
    """
    writer = SOPAgent(name="Tech_Writer", role_prompt=writer_prompt)
    
    # 初始化审查 Agent
    reviewer_prompt = """
    你是一位严苛的设备安规审查专家，精通 GB 9706.1 等医疗电气设备安全标准。
    你需要审查起草工程师提交的 SOP 文档。
    重点检查：
    1. 危险源提示是否到位。
    2. 专业术语是否准确。尤其注意：S10 必须被正确定义为"功能接地"，S1 必须被正确定义为"断相"。
    如果发现问题，请列出修改建议，并要求重写。
    如果完全符合标准，请在回复的最末尾加上 "[APPROVED]" 标签。
    """
    reviewer = SOPAgent(name="Compliance_Reviewer", role_prompt=reviewer_prompt)
    
    print("="*50)
    print("🚀 启动自动化 SOP 生成与审查流程...")
    print("="*50)

    # 阶段 1：起草初稿
    draft_prompt = f"请为以下设备编写 SOP：{device_info}"
    current_draft = writer.generate_response(draft_prompt)
    print(f"\n--- 【初稿生成完毕】 ---\n{current_draft}")
    
    # 阶段 2：多 Agent 审查与修改循环
    for i in range(max_iterations):
        print(f"\n>>> 正在进行第 {i+1} 轮安规审查...")
        
        review_feedback = reviewer.generate_response(f"请审查这份 SOP 草案：\n\n{current_draft}")
        print(f"\n--- 【审查意见】 ---\n{review_feedback}")
        
        if "[APPROVED]" in review_feedback:
            print("\n✅ 审查通过！SOP 已达到合规标准。")
            break
            
        if i < max_iterations - 1:
            print("\n⚠️ 审查未通过，Writer 正在根据反馈进行修正...")
            # 将审查意见喂给起草者，进行重写
            revision_prompt = f"这是安规专家的审查意见：\n{review_feedback}\n请根据意见严格修改你的 SOP，并输出修改后的完整版本。"
            current_draft = writer.generate_response(revision_prompt)
            print(f"\n--- 【修正后稿件】 ---\n{current_draft}")
        else:
            print("\n❌ 达到最大修改次数，请人工介入处理未决的合规问题。")
            
    return current_draft

# 运行示例
if __name__ == "__main__":
    # 输入一个具体的测试场景需求
    test_device_request = """
    设备：医疗漏电流测试仪
    任务：进行对地漏电流和患者漏电流的常规测试。
    注意：在测试过程中需要切换不同的状态，包括正常状态、单一故障状态下的测试，请在步骤中体现控制开关的切换逻辑。
    """
    
    final_sop = run_sop_multi_agent_system(test_device_request)
# multi-agent-sop-generator
