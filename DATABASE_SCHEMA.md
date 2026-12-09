# مخطط قاعدة بيانات Google Sheets

| الورقة | الأعمدة |
|---|---|
| Students | student_id, student_number, full_name, grade, section, pin_hash, active, created_at |
| Classes | class_id, grade, section, teacher_name, active |
| Exams | exam_id, title, subject, grade, total_marks, duration_minutes, model_count, status, starts_at, ends_at |
| Questions | question_id, exam_id, model_id, position, type, stem, options_json, correct_answer_json, marks, reference, learning_outcome |
| ExamModels | model_id, exam_id, model_name, question_ids_json, active |
| Attempts | attempt_id, student_id, exam_id, model_id, status, started_at, submitted_at, last_save_at, expires_at, raw_score, final_score, published |
| Answers | answer_id, attempt_id, question_id, answer_json, saved_at, auto_score, manual_score, review_status |
| PracticalResults | practical_id, attempt_id, question_id, project_url, project_json_url, test_summary_json, automated_score, manual_score, review_reason |
| AuditLog | event_id, timestamp, actor_type, actor_id, action, attempt_id, details_json, ip_hash |
| Settings | key, value, updated_at |

العلاقات الأساسية:

- Student.student_id مرتبط بـ Attempt.student_id.
- Exam.exam_id مرتبط بـ Attempt.exam_id وQuestion.exam_id.
- ExamModel.model_id مرتبط بـ Attempt.model_id وQuestion.model_id.
- Attempt.attempt_id مرتبط بـ Answer.attempt_id وPracticalResults.attempt_id.
- Question.question_id مرتبط بـ Answer.question_id وPracticalResults.question_id.

لا يستخدم اسم الطالب كمفتاح أساسي، ويستخدم رقم معرف فريد للطالب والمحاولة والسؤال والنموذج.

