# online-shop-gitops

Nguồn sự thật cho mọi thứ chạy trên Kubernetes của Online Shop. Argo CD đọc repo này và đưa cụm về đúng trạng thái ở đây.
Không ai deploy bằng tay: muốn đổi gì trên cụm thì mở Pull Request vào repo này.

```text
online-shop-gitops/
├── bootstrap/                 # áp dụng bằng tay đúng 1 lần khi dựng cụm
│   ├── project.yaml           # AppProject online-shop
│   └── dev.yaml               # Application gốc (app of apps) của môi trường dev
├── apps/
│   └── dev/                   # mỗi service một Argo CD Application
│       ├── postgres.yaml
│       ├── shops.yaml
│       └── orders.yaml
├── charts/
│   └── microservice/          # Helm chart dùng chung cho mọi service
└── environments/
    └── dev/
        ├── postgres/          # YAML thuần: StatefulSet, Service, Secret, script tạo database
        ├── shops/values.yaml  # CI của repo shops cập nhật image.tag ở đây
        └── orders/values.yaml # CI của repo orders cập nhật image.tag ở đây
```

Thêm môi trường mới (ví dụ prod): sao chép `apps/dev` thành `apps/prod`, `environments/dev` thành `environments/prod`,
đổi namespace và đường dẫn, rồi tạo `bootstrap/prod.yaml`.
