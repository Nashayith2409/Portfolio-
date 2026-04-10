import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Mail, Phone, MapPin, Briefcase } from "lucide-react";
import { motion } from "framer-motion";

export default function Portfolio() {
  return (
    <div className="min-h-screen bg-gray-50 p-6">
      {/* Header */}
      <div className="text-center mb-10">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-4xl font-bold"
        >
          Abdul Nashayith
        </motion.h1>
        <p className="text-gray-600 mt-2">
          Accountant | Internal Audit | SAP FICO | VAT Specialist
        </p>
        <p className="text-sm text-gray-500">UAE | Open to Opportunities</p>
      </div>

      {/* About */}
      <Card className="mb-6">
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">About Me</h2>
          <p className="text-gray-700">
            Finance professional with 4+ years of experience in accounting, internal audit,
            VAT compliance, and financial reporting across GCC industries. Skilled in SAP FICO,
            reconciliations, and month-end closing.
          </p>
        </CardContent>
      </Card>

      {/* Skills */}
      <Card className="mb-6">
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Key Skills</h2>
          <div className="grid grid-cols-2 md:grid-cols-3 gap-2 text-sm">
            {[
              "Financial Reporting",
              "Internal Audit",
              "VAT Compliance",
              "SAP FICO",
              "Bank Reconciliation",
              "Accounts Payable",
              "Accounts Receivable",
              "General Ledger",
              "Budgeting",
              "Excel Reporting",
              "Month End Closing",
              "Cost Control",
            ].map((skill) => (
              <div key={skill} className="bg-white p-2 rounded shadow text-center">
                {skill}
              </div>
            ))}
          </div>
        </CardContent>
      </Card>

      {/* Experience */}
      <Card className="mb-6">
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Experience</h2>
          <div className="space-y-3">
            <div>
              <h3 className="font-semibold">Accountant / Internal Audit</h3>
              <p className="text-sm text-gray-600">GCC Experience (4+ Years)</p>
              <p className="text-gray-700 text-sm">
                Managed financial reporting, VAT filing, audits, reconciliations,
                and supported month-end closing processes.
              </p>
            </div>
          </div>
        </CardContent>
      </Card>

      {/* Contact */}
      <Card className="mb-6">
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Contact</h2>
          <div className="space-y-2 text-gray-700">
            <p className="flex items-center gap-2"><Mail size={16}/> your-email@example.com</p>
            <p className="flex items-center gap-2"><Phone size={16}/> +971 XX XXX XXXX</p>
            <p className="flex items-center gap-2"><MapPin size={16}/> Dubai, UAE</p>
          </div>
          <Button className="mt-4">Download Resume</Button>
        </CardContent>
      </Card>
    </div>
  );
}
