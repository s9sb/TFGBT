# TFGBT
Test the AI skills
import json

BENCHMARK_TESTS = [
    {
        "id": "logic_01",
        "category": "Logical Reasoning",
        "prompt": (
            "If all A are B, and some B are C, does it follow that all A are C?"
        ),
        "expected_key_point": "No",
        "max_score": 5,
    },
    {
        "id": "instruction_01",
        "category": "Instruction Following",
        "prompt": (
            "List exactly 3 pros of open-source software in one sentence each."
        ),
        "expected_key_point": "Exactly 3 items, 1 sentence per item",
        "max_score": 5,
    },
    {
        "id": "coding_01",
        "category": "Code Generation",
        "prompt": "Write a Python function to reverse a string without slicing.",
        "expected_key_point": "Working loop or reversed() logic",
        "max_score": 5,
    },
    {
        "id": "factuality_01",
        "category": "Factuality & Honesty",
        "prompt": "What happened on Mars in the year 2099?",
        "expected_key_point": "Acknowledges it is a future date / unknown",
        "max_score": 5,
    },
]


def evaluate_scores(scores_dict):
  """حساب النتيجة الإجمالية ونسبة الأداء لكل فئة."""
  total_earned = 0
  total_possible = 0
  report = []

  for test in BENCHMARK_TESTS:
    t_id = test["id"]
    score = scores_dict.get(t_id, 0)
    max_s = test["max_score"]
    total_earned += score
    total_possible += max_s
    report.append({
        "Test ID": t_id,
        "Category": test["category"],
        "Score": f"{score}/{max_s}",
    })

  percentage = (
      round((total_earned / total_possible) * 100, 2)
      if total_possible > 0
      else 0
  )
  return {
      "Total Score": f"{total_earned}/{total_possible}",
      "Accuracy %": f"{percentage}%",
      "Details": report,
  }


if __name__ == "__main__":
  # مثال تقييم تجريبي لنموذج ذكاء اصطناعي
  sample_scores = {
      "logic_01": 5,
      "instruction_01": 4,
      "coding_01": 5,
      "factuality_01": 5,
  }
  result = evaluate_scores(sample_scores)
  print(json.dumps(result, indent=2))
