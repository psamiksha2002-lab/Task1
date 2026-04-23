# Task1
// ========================= // FULL WALLET SERVICE PROJECT // =========================

// ---------- pom.xml ---------- <project xmlns="http://maven.apache.org/POM/4.0.0"> <modelVersion>4.0.0</modelVersion> <groupId>com.wallet</groupId> <artifactId>wallet-service</artifactId> <version>1.0</version>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
  </parent>  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency><dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
</dependency>

<dependency>
  <groupId>org.liquibase</groupId>
  <artifactId>liquibase-core</artifactId>
</dependency>

<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
</dependency>

  </dependencies>
</project>// ---------- WalletApplication.java ---------- @SpringBootApplication public class WalletApplication { public static void main(String[] args) { SpringApplication.run(WalletApplication.class, args); } }

// ---------- Entity ---------- @Entity public class Wallet { @Id private UUID id;

private BigDecimal balance;

@Version
private Long version;

// getters setters

}

// ---------- Repository ---------- @Repository public interface WalletRepository extends JpaRepository<Wallet, UUID> {}

// ---------- DTO ---------- public class WalletRequest { public UUID walletId; public String operationType; public BigDecimal amount; }

// ---------- Exceptions ---------- @ResponseStatus(HttpStatus.NOT_FOUND) class NotFoundException extends RuntimeException { public NotFoundException(String msg) { super(msg); } }

@ResponseStatus(HttpStatus.BAD_REQUEST) class InsufficientFundsException extends RuntimeException {}

// ---------- Service ---------- @Service public class WalletService {

@Autowired
private WalletRepository repo;

@Transactional
public void process(WalletRequest req) {
    Wallet wallet = repo.findById(req.walletId)
            .orElseThrow(() -> new NotFoundException("Wallet not found"));

    if ("WITHDRAW".equals(req.operationType)) {
        if (wallet.getBalance().compareTo(req.amount) < 0) {
            throw new InsufficientFundsException();
        }
        wallet.setBalance(wallet.getBalance().subtract(req.amount));
    } else {
        wallet.setBalance(wallet.getBalance().add(req.amount));
    }

    repo.save(wallet);
}

public Wallet get(UUID id) {
    return repo.findById(id)
            .orElseThrow(() -> new NotFoundException("Wallet not found"));
}

}

// ---------- Controller ---------- @RestController @RequestMapping("/api/v1") public class WalletController {

@Autowired
private WalletService service;

@PostMapping("/wallet")
public ResponseEntity<?> update(@RequestBody WalletRequest req) {
    service.process(req);
    return ResponseEntity.ok().build();
}

@GetMapping("/wallets/{id}")
public Wallet get(@PathVariable UUID id) {
    return service.get(id);
}

}

// ---------- Liquibase ---------- // resources/db/changelog/db.changelog-master.xml <databaseChangeLog> <changeSet id="1" author="dev"> <createTable tableName="wallet"> <column name="id" type="UUID"> <constraints primaryKey="true"/> </column> <column name="balance" type="NUMERIC"/> <column name="version" type="BIGINT"/> </createTable> </changeSet> </databaseChangeLog>

// ---------- application.yml ---------- spring: datasource: url: jdbc:postgresql://db:5432/wallet username: user password: pass jpa: hibernate: ddl-auto: none liquibase: change-log: classpath:db/changelog/db.changelog-master.xml

// ---------- Dockerfile ---------- FROM openjdk:17 COPY target/wallet-service.jar app.jar ENTRYPOINT ["java","-jar","/app.jar"]

// ---------- docker-compose.yml ---------- version: '3.8' services: db: image: postgres:15 environment: POSTGRES_DB: wallet POSTGRES_USER: user POSTGRES_PASSWORD: pass ports: - "5432:5432"

app: build: . depends_on: - db ports: - "8080:8080"

// ---------- Test ---------- @SpringBootTest @AutoConfigureMockMvc class WalletControllerTest {

@Autowired
private MockMvc mockMvc;

@Test
void testDeposit() throws Exception {
    String json = """
    {
      "walletId":"123e4567-e89b-12d3-a456-426614174000",
      "operationType":"DEPOSIT",
      "amount":1000
    }
    """;

    mockMvc.perform(post("/api/v1/wallet")
            .contentType(MediaType.APPLICATION_JSON)
            .content(json))
            .andExpect(status().isOk());
}

}
