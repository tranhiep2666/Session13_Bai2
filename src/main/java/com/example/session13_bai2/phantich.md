Hibernate (JPA) cần một khóa chính (Primary Key) để:

Định danh duy nhất mỗi bản ghi trong bảng ↔ mỗi object trong Java
Quản lý vòng đời entity (persist, merge, delete, cache…)
So sánh và tracking state (dirty checking)
Map quan hệ (OneToMany, ManyToOne…) một cách chính xác

Cách cấu hình tên bảng khác với tên class
Hibernate mặc định:
Tên bảng = tên class (Medicine)
Có thể bị case-sensitive tùy DB