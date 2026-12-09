# NT548 — Bài thực hành DevOps cơ bản

Đây là kho lưu trữ các bài thực hành của nhóm cho môn **NT548** tại Trường Đại học Công nghệ Thông tin (UIT). Mỗi bài lab có một thư mục riêng chứa mã nguồn và hướng dẫn thực hành.

## Các bài lab

- [Lab 01 — Infrastructure as Code (IaC)](lab01/README.md) — Triển khai hạ tầng mạng trên AWS bằng Terraform và AWS CloudFormation.

## GitHub Actions cho Terraform (bài thực hành 02, câu 1)

Workflow [terraform-lab01.yml](.github/workflows/terraform-lab01.yml) tự chạy kiểm tra định dạng, cú pháp, test Terraform và Checkov khi mã Terraform được đẩy lên nhánh `main` hoặc `lab02-github-actions`. Checkov hiện còn các cảnh báo cần phân loại; workflow ghi số lượng cảnh báo vào phần Summary và chỉ dừng khi không phân tích được mã Terraform. Kết quả Checkov không được coi là đã đạt toàn bộ chính sách.

Chi tiết 12 cảnh báo và danh sách ảnh minh chứng cần chụp trên AWS Console: [LAB02-CAU1-CHECKOV.md](LAB02-CAU1-CHECKOV.md).

Để triển khai trong AWS Academy Learner Lab:

1. Hoàn tất việc chuyển state cục bộ sang S3 backend trong `lab01/terraform/backend.tf`. Kiểm tra `terraform state list` vẫn có 18 tài nguyên trước khi dùng workflow triển khai.
2. Tại GitHub repository, mở **Settings → Secrets and variables → Actions**. Tạo ba **repository secrets** `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` từ mục **AWS Details → AWS CLI** của phiên lab đang chạy. Tạo ba **repository variables** `SSH_CIDR` (IP quản trị dạng `/32`), `AMI_ID` (AMI hợp lệ ở `us-east-1`) và `EC2_KEY_NAME` (tên EC2 key pair, ví dụ `vockey`). Không đưa khóa AWS, `terraform.tfvars` hoặc state lên Git.
3. Mở **Actions → Terraform Lab 01 → Run workflow**, bật `deploy` để chạy `plan` rồi `apply`. Workflow dừng nếu plan có thao tác xóa tài nguyên. Sau khi chạy, kiểm tra Terraform outputs và tài nguyên trên AWS Console.

Credential của Learner Lab hết hạn theo phiên. Cập nhật cả ba secrets khi khởi động phiên mới trước khi chạy deploy.

## Azure Pipelines và CloudFormation (bài thực hành 02, câu 2)

[Azure Pipelines](azure-pipelines.yml) lấy mã từ GitHub trên nhánh `lab02-codepipeline`, chạy `cfn-lint`, đóng gói template và chạy Taskcat trên AWS. Khi kiểm thử đạt, Azure gọi `aws cloudformation deploy` để triển khai chính gói vừa kiểm thử. Taskcat tạo và thu hồi một stack thử riêng.

### Thiết lập và chạy

1. Mở phiên AWS Academy Learner Lab. Dùng AMI Amazon Linux 2023 x86_64 và key pair ở `us-east-1`. Lấy IPv4 công khai của máy dùng để SSH và thêm `/32`.
2. Trong Azure DevOps, chọn **Pipelines → New pipeline → GitHub** và chọn repo `DontMadWhenBad/nt548-labs`. Chọn **Existing Azure Pipelines YAML file**, nhánh `lab02-codepipeline` và đường dẫn `/azure-pipelines.yml`.
3. Trong **Variables**, thêm `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` và `AWS_SESSION_TOKEN` từ **AWS Details → AWS CLI** của cùng phiên lab. Đánh dấu cả ba là secret. Cập nhật cả ba khi credential hết hạn. Thêm `SSH_CIDR`, `AMI_ID` và `KEY_NAME` (ví dụ `vockey` nếu có trong EC2).
4. Chạy pipeline trên nhánh `lab02-codepipeline`. Pipeline tự tạo hoặc cập nhật stack `nt548-azure-artifacts` để chuẩn bị bucket S3. Khi Taskcat đạt, pipeline tạo hoặc cập nhật stack hạ tầng `nt548-cfn-lab02-azure-direct`.

### Kiểm tra kết quả và minh chứng

1. Trong Azure Pipelines, chụp log **Lint CloudFormation templates**, kết quả Taskcat và bước **Deploy the tested stack with CloudFormation**. Tải artifact `taskcat-report` để lấy báo cáo HTML.
2. Trong CloudFormation ở `us-east-1`, mở stack `nt548-cfn-lab02-azure-direct`. Xác nhận trạng thái `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE` và chụp tab **Resources** hoặc **Outputs**.
3. Trong VPC và EC2 Console, kiểm tra VPC, NAT Gateway, Route Tables, Security Groups và hai EC2. Route mặc định của subnet private phải trỏ đến NAT Gateway.
4. Khi AWS báo lỗi, mở tab **Events** của stack lỗi và ghi lại **Status reason** của resource thất bại. Giữ ảnh lỗi quyền CodeBuild hoặc CodePipeline nếu dùng để trình bày lý do đổi quy trình. Che thông tin xác thực AWS trong ảnh.
