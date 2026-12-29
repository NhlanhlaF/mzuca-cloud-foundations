# Mini Cloud Architecture Design
flowchart LR
 subgraph VPCNet["AMAZON VPC | 10.0.0.0/16"]
        EC2["🖥️ AMAZON EC2<br>Application server running<br>the storefront"]
        RDS["🗄️ AMAZON RDS<br>Customer and order database"]
  end
 subgraph VPC["AWS CLOUD | REGION"]
        VPCNet
        S3["🪣 AMAZON S3<br>Product image storage"]
  end
    Customers["👥 ONLINE<br>CUSTOMERS"] -- HTTPS --> EC2
    EC2 -- SQL --> RDS
    EC2 -- images --> S3
    RDS -- metrics & logs --> CloudWatch["📊 AMAZON CLOUDWATCH<br>Metrics | logs | alarms<br>across every service"]
    EC2 -- metrics & logs --> CloudWatch
    S3 -- metrics & logs --> CloudWatch
    IAM["👤 AWS IAM<br>Access control and roles"] -. authorises .-> EC2 & RDS & S3

     EC2:::ec2Style
     RDS:::rdsStyle
     S3:::s3Style
     Customers:::customerStyle
     IAM:::iamStyle
     CloudWatch:::cwStyle
    classDef vpcStyle stroke:#2dd4bf,fill:#f0fdfa
    classDef ec2Style stroke:#fb923c,fill:#fff7ed
    classDef rdsStyle stroke:#38bdf8,fill:#f0f9ff
    classDef s3Style stroke:#a3e635,fill:#f7fee7
    classDef iamStyle stroke:#a78bfa,fill:#f5f3ff
    classDef cwStyle stroke:#f87171,fill:#fef2f2
    classDef customerStyle stroke:#818cf8,fill:#eef2ff
