import { Card, CardContent } from "@/components/ui/card";
import { Phone } from "lucide-react";

export default function PublicSupportWebsite() {
  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center p-6">
      <Card className="max-w-xl w-full rounded-2xl shadow-lg">
        <CardContent className="p-8 text-center space-y-6">
          <h1 className="text-3xl font-bold text-gray-900">
            Shri Harinarayan Chauhan
          </h1>
          <h2 className="text-xl font-semibold text-gray-700">
            Devari APP – Public Support
          </h2>

          <p className="text-gray-600">
            This platform is dedicated to public support, assistance, and
            community engagement. Please feel free to reach out using the
            contact details below.
          </p>

          <div className="flex items-center justify-center gap-2 text-lg font-medium text-gray-800">
            <Phone className="w-5 h-5" />
            <span>Contact Number:</span>
            <span className="font-bold">97935454535</span>
          </div>

          {/* WhatsApp Button */}
            © {new Date         
