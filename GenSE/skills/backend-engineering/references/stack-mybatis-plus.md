# 技术栈模块：MyBatis-Plus

本文件为可自由组合的**独立技术栈模块**，适用于持久层采用 MyBatis-Plus 的 Java 后端项目。

## 1. 基础配置与样板消除

1. **充分发挥内置 CRUD 与分页能力**
   - 注册 MyBatis-Plus 分页插件（`PaginationInnerInterceptor`），实体 Mapper 统一继承 `BaseMapper<T>`。
   - 单表增删改查、常规字段过滤与分页查询直接使用 `BaseMapper` 内置方法及 `LambdaQueryWrapper` / `LambdaUpdateWrapper`。
2. **枚举映射**
   - 实体中的业务状态、类型等有限集合字段直接使用枚举类型，配合 MyBatis-Plus 标准枚举映射持久化稳定编码。

## 2. Wrapper 与 Mapper 显式 SQL 的分工边界

1. **Wrapper 统一收口在持久层接口**
   - 单表条件查询、条件更新和分页优先在对应实体的 `BaseMapper` 接口中通过 `default` 方法配合 `LambdaQueryWrapper` / `LambdaUpdateWrapper` 实现，对外暴露具有业务语义的方法。
   - Service 层只依赖持久层接口的业务方法，不在 Service 层直接拼接 Wrapper；同时避免为了包装 `BaseMapper` 而额外新建一层无意义的转发类。
2. **复杂查询与并发原子更新下沉至 Mapper SQL**
   - 当查询涉及多表关联聚合、复杂动态条件组合，或涉及高并发原子条件更新（如在 `UPDATE` 的 `WHERE` 子句中校验库存/配额余量并原子递增占用量）与显式行锁时，将其下沉至 Mapper 中编写清晰的显式 SQL，并检查受影响行数；迁移完成后同步清理失去调用方的旧方法及 XML。
   - **注解与 XML 分工**：仅简短、条件固定的静态 SQL（如单条显式行锁查询或简单原子条件 `UPDATE`）使用 `@Select` / `@Update` 注解；凡包含 `<if>`、`<foreach>` 等动态标签或较长的多表关联聚合 SQL，统一放在 Mapper XML 中，不在注解内拼接 `<script>` 动态脚本。
