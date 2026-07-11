BAI 3: Doc hieu & Do loi qua Prompt

PHAN TICH CAC LOI VI PHAM CLEAN CODE CUA MA NGUON

1. Vi pham SRP (Single Responsibility Principle): Lop ReportGenerator dong thoi dam nhieu nhiem vu: doc file, phan tich du lieu, tinh tong tien, loc don hang, va ghi file.

2. Ham gen() qua dai, lam nhieu viec cung luc.

3. Dat ten bien sai quy tac: f, out, l, r, p, t, list, amt, w - khong ro nghia, gay kho doc.

4. Thieu kiem tra null va rong: Khong kiem tra file ton tai hay khong, khong kiem tra du lieu dong null.

5. Xu ly ngoai le kem: Chi khai bao throws Exception, khong bat IOException cu the, khong xu ly NumberFormatException khi parseDouble.

6. Khong dong resources an toan: Su dung BufferedReader va PrintWriter trong try-finally hoac try-with-resources.

7. Hardcode duong dan: Tham so f va out duoc truyen truc tiep, nhung khong co logging ghi vet cac buoc thuc thi.

8. Thieu logging: Su dung System.out.println thay vi thu vien logging chuyen nghiep.

9. Xu ly loi gay sap luong: Khi gap dong loi NumberFormatException, chuong trinh se crash thay vi bo qua dong do va tiep tuc xu ly.

NOI DUNG 3 LUOT PROMPT

Vong 1 (Robustness):
"Hay dong vai tro la Senior Java Developer. Toi co doan code cu (ben duoi) can refactor de tang do manh me (Robustness). Bo sung kiem tra null, rong, xu ly ngoai le an toan IOException va NumberFormatException bang cach bo qua dong loi ma khong lam sap luong chinh. Su dung try-with-resources de dam bao dong resources tu dong. Chi tra ve ma nguon Java da sua.

Ma nguon cu:
import java.io.*;
import java.util.*;

public class ReportGenerator {
    public void gen(String f, String out) throws Exception {
        BufferedReader r = new BufferedReader(new FileReader(f));
        String l;
        double t = 0;
        List<String> list = new ArrayList<>();
        while ((l = r.readLine()) != null) {
            String[] p = l.split(",");
            if (p[2].equals("COMPLETED")) {
                double amt = Double.parseDouble(p[1]);
                if (amt > 100) {
                    t += amt;
                    list.add(p[0]);
                }
            }
        }
        r.close();
        PrintWriter w = new PrintWriter(new FileWriter(out));
        w.println("Total: " + t);
        for (String id : list) {
            w.println("Order ID: " + id);
        }
        w.close();
        System.out.println("Done processing " + f);
    }
}"

Vong 2 (Clean Code & SRP):
"Hay tiep tuc refactor ma nguon Java duoi day (da duoc xu ly Robustness). Tach lop ReportGenerator thanh cac phuong thuc hoac lop rieng biet dam nhan cac nhiem vu don nhat: Doc file (readOrders), Xu ly tinh toan (processOrders), Ghi file (writeReport). Doi ten bien ro nghia theo quy uoc CamelCase. Dam bao tuan thu SRP.

Ma nguon da xu ly Robustness:
[ma nguon tu vong 1]"

Vong 3 (Logging & Context Tuning):
"Hay tiep tuc refactor ma nguon Java duoi day (da duoc tach SRP). Tich hop thu vien Lombok va @Slf4j de thay the dong lenh System.out.println(). Trich xuat cac tham so hardcode (duong dan file, amount threshold) ra ngoai cau hinh hoac truyen dong qua tham so phuong thuc.

Ma nguon da xu ly SRP:
[ma nguon tu vong 2]"

MA NGUON JAVA HOAN CHINH SAU TOI UU

```java
import java.io.*;
import java.util.*;
import lombok.extern.slf4j.Slf4j;

@Slf4j
public class ReportGenerator {

    private static final double AMOUNT_THRESHOLD = 100.0;

    public void generateReport(String inputFilePath, String outputFilePath) {
        log.info("Starting report generation from: {} to: {}", inputFilePath, outputFilePath);

        List<Order> validOrders = readOrders(inputFilePath);
        ReportResult result = processOrders(validOrders);
        writeReport(result, outputFilePath);

        log.info("Completed processing file: {}", inputFilePath);
    }

    private List<Order> readOrders(String inputFilePath) {
        List<Order> orders = new ArrayList<>();
        File file = new File(inputFilePath);

        if (!file.exists() || !file.isFile()) {
            log.error("Input file not found: {}", inputFilePath);
            return orders;
        }

        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            String line;
            int lineNumber = 0;
            while ((line = reader.readLine()) != null) {
                lineNumber++;
                if (line == null || line.trim().isEmpty()) {
                    log.warn("Skipping empty line at line {}", lineNumber);
                    continue;
                }

                String[] parts = line.split(",");
                if (parts.length < 3) {
                    log.warn("Skipping malformed line {}: insufficient fields", lineNumber);
                    continue;
                }

                String orderId = parts[0].trim();
                if (orderId.isEmpty()) {
                    log.warn("Skipping line {}: empty order ID", lineNumber);
                    continue;
                }

                String status = parts[2].trim();
                if (!"COMPLETED".equalsIgnoreCase(status)) {
                    log.debug("Skipping order {}: status is {}", orderId, status);
                    continue;
                }

                try {
                    double amount = Double.parseDouble(parts[1].trim());
                    orders.add(new Order(orderId, amount));
                } catch (NumberFormatException e) {
                    log.warn("Skipping order {} at line {}: invalid amount format '{}'", orderId, lineNumber, parts[1]);
                }
            }
        } catch (IOException e) {
            log.error("Error reading input file: {}", inputFilePath, e);
        }

        log.info("Read {} valid orders from file", orders.size());
        return orders;
    }

    private ReportResult processOrders(List<Order> orders) {
        double totalAmount = 0.0;
        List<String> validOrderIds = new ArrayList<>();

        for (Order order : orders) {
            if (order.amount() > AMOUNT_THRESHOLD) {
                totalAmount += order.amount();
                validOrderIds.add(order.id());
                log.debug("Order {} with amount {} exceeds threshold and is included", order.id(), order.amount());
            } else {
                log.debug("Order {} with amount {} is below threshold, skipped", order.id(), order.amount());
            }
        }

        log.info("Processed {} orders, total amount: {}", validOrderIds.size(), totalAmount);
        return new ReportResult(totalAmount, validOrderIds);
    }

    private void writeReport(ReportResult result, String outputFilePath) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total: " + result.totalAmount());
            for (String orderId : result.orderIds()) {
                writer.println("Order ID: " + orderId);
            }
            log.info("Report written to: {}", outputFilePath);
        } catch (IOException e) {
            log.error("Error writing report to: {}", outputFilePath, e);
        }
    }

    private record Order(String id, double amount) {}
    private record ReportResult(double totalAmount, List<String> orderIds) {}
}
```
