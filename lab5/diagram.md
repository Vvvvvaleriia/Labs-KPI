```plantuml
@startuml
top to bottom direction

skinparam packageStyle rectangle
skinparam ranksep 45

title Reservation System Architecture

actor "Visitor" as Visitor
actor "Registered User" as User
actor "Administrator" as Admin

rectangle "Reservation System" {

    component "WebUI" as UI

    package "Backend" {

        package "API" as ApiLayer {
            interface "IApplicationAPI" as IAPI
            component "BackendAPI" as API
        }

        package "Services" {
            interface "IAuthentication" as IAuth
            interface "IUser" as IUser
            interface "ITable" as ITable
            interface "ITableType" as ITableType
            interface "IReservation" as IReservation
            interface "IReview" as IReview

            component "AuthService" as Auth
            component "UserService" as UserSvc
            component "TableService" as TableSvc
            component "TableTypeService" as TypeSvc
            component "ReservationService" as ReservationSvc
            component "ReviewService" as ReviewSvc
        }

        package "Data Access" {
            interface "IUserRepository" as IUserRepo
            interface "ITableRepository" as ITableRepo
            interface "ITableTypeRepository" as ITypeRepo
            interface "IReservationRepository" as IReservationRepo
            interface "IReviewRepository" as IReviewRepo
            interface "IEmailConfirmationRepository" as IEmailRepo

            component "UserRepository" as UserRepository
            component "TableRepository" as TableRepository
            component "TableTypeRepository" as TypeRepository
            component "ReservationRepository" as ReservationRepository
            component "ReviewRepository" as ReviewRepository
            component "EmailConfirmationRepository" as EmailRepository
        }
    }

    database "Database" as DB
}

package "External System" {
    interface "IEmailService" as IEmailService
    component "Email Service" as EmailService
}


Visitor -- UI
User -- UI
Admin -- UI


UI ..> IAPI : HTTP
IAPI -- API

API ..> IAuth
API ..> IUser
API ..> ITable
API ..> ITableType
API ..> IReservation
API ..> IReview

IAuth -- Auth
IUser -- UserSvc
ITable -- TableSvc
ITableType -- TypeSvc
IReservation -- ReservationSvc
IReview -- ReviewSvc

Auth ..> IUserRepo
UserSvc ..> IUserRepo

TableSvc ..> ITableRepo
TableSvc ..> ITypeRepo
TableSvc ..> IReservationRepo

TypeSvc ..> ITypeRepo

ReservationSvc ..> ITableRepo
ReservationSvc ..> IReservationRepo
ReservationSvc ..> IEmailRepo

ReviewSvc ..> IReservationRepo
ReviewSvc ..> IReviewRepo

IUserRepo -- UserRepository
ITableRepo -- TableRepository
ITypeRepo -- TypeRepository
IReservationRepo -- ReservationRepository
IReviewRepo -- ReviewRepository
IEmailRepo -- EmailRepository

UserRepository --> DB
TableRepository --> DB
TypeRepository --> DB
ReservationRepository --> DB
ReviewRepository --> DB
EmailRepository --> DB

ReservationSvc ..> IEmailService : sends confirmation
IEmailService -- EmailService
@enduml
```
