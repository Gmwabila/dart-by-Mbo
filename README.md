# dart-by-Mbo
Welcome! This repository is home to my ongoing Dart projects. This first project is a small application I built to help a friend manage aspects of his family business. I love bringing ideas to life through code, and I look forward to expanding this description and adding more features over time.
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (context) => InvestmentData(),
      builder: (context, child) => const FamilyInvestmentApp(),
    ),
  );
}

class InvestmentData extends ChangeNotifier {
  final double initialInvestment = 4000.0;
  final double monthlyTarget = 2000.0;
  
  int _paymentsReceived = 2;
  bool _notificationsEnabled = true;

  int get paymentsReceived => _paymentsReceived;
  double get totalCollected => _paymentsReceived * monthlyTarget;
  bool get notificationsEnabled => _notificationsEnabled;

  void toggleNotifications(bool value) {
    _notificationsEnabled = value;
    notifyListeners();
  }

  void recordPayment() {
    _paymentsReceived++;
    notifyListeners();
  }
}

class FamilyInvestmentApp extends StatelessWidget {
  const FamilyInvestmentApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.brown),
        useMaterial3: true,
      ),
      home: const DashboardScreen(),
    );
  }
}

class DashboardScreen extends StatelessWidget {
  const DashboardScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final data = Provider.of<InvestmentData>(context);

    return Scaffold(
      appBar: AppBar(
        title: const Text("Family Woods Investment"),
        centerTitle: true,
      ),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            const HeaderCard(),
            const SizedBox(height: 16),
            StatOverview(
              totalCollected: data.totalCollected,
              paymentCount: data.paymentsReceived,
            ),
            const SizedBox(height: 24),
            Card(
              elevation: 2,
              child: SwitchListTile(
                title: const Text("Monthly Payment Reminders"),
                subtitle: const Text("Friendly automated nudge for Dad"),
                value: data.notificationsEnabled,
                onChanged: (val) => data.toggleNotifications(val),
                secondary: const Icon(Icons.calendar_month, color: Colors.brown),
              ),
            ),
            const SizedBox(height: 24),
            SizedBox(
              width: double.infinity,
              height: 50,
              child: FilledButton.icon(
                onPressed: () => data.recordPayment(),
                icon: const Icon(Icons.add_circle_outline),
                label: const Text("Log New Monthly Payment"),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class HeaderCard extends StatelessWidget {
  const HeaderCard({super.key});
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
        color: Colors.brown.shade50,
        borderRadius: BorderRadius.circular(16),
      ),
      child: const Column(
        children: [
          Icon(Icons.forest, size: 48, color: Colors.brown),
          SizedBox(height: 8),
          Text(
            "Long-term Investment",
            style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
          ),
          Text("Supporting our family business journey"),
        ],
      ),
    );
  }
}

class StatOverview extends StatelessWidget {
  final double totalCollected;
  final int paymentCount;

  const StatOverview({
    super.key,
    required this.totalCollected,
    required this.paymentCount,
  });

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Expanded(
          child: StatTile(
            label: "Total Collected",
            value: "\$${totalCollected.toInt()}",
          ),
        ),
        const SizedBox(width: 16),
        Expanded(
          child: StatTile(
            label: "Payments Logged",
            value: "$paymentCount",
          ),
        ),
      ],
    );
  }
}

class StatTile extends StatelessWidget {
  final String label;
  final String value;

  const StatTile({super.key, required this.label, required this.value});

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            Text(label, style: const TextStyle(fontSize: 12, color: Colors.grey)),
            const SizedBox(height: 4),
            Text(value, style: const TextStyle(fontSize: 22, fontWeight: FontWeight.bold)),
          ],
        ),
      ),
    );
  }
}
