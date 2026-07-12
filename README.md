# task-crud-practice

## 概要
COACHTECH 教材 Tutorial 11-2「タスク管理APIのCRUD実装」で作成した成果物です。
APIのCRUDを実装し動作を検証。

## 使用技術
- PHP 8.5.7
- Laravel 10.50.2 + Sail
- REST API（CRUD）
- API Resources、FormRequest（バリデーション）

## 学んだこと
- APIのCRUD実装方法
- ステータスコード
- API Resources / FormRequest によるレスポンス整形とバリデーション

## 動作確認
1. GET /api/tasksでタスク一覧が取得できる（200）
2. POST /api/tasksでタスクを作成できる（201）
3. GET /api/tasks/{id}でタスク詳細が取得できる（200）
4. PUT /api/tasks/{id}でタスクを更新できる（200）
5. バリデーションエラー時に422が返る