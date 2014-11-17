[StringWithoutPostfixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutPostfixTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullPostfixFail() {
		String referenceA = null;
		String postfix = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithNullPostfixFail() {
		String referenceA = "";
		String postfix = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNullPostfixFail() {
		String referenceA = "okay";
		String postfix = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithEmptyPostfixFail() {
		String referenceA = null;
		String postfix = "";
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testStringEmptyWithEmptyPostfixNoFail() {
		String referenceA = "";
		String postfix = "";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptyPostfixFail() {
		String referenceA = "okay";
		String postfix = "";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingPostfixFailMessage() {
		String referenceA = "okay";
		String postfix = "xyz";
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "addition info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfixNoFail() {
		String referenceA = "okay";
		String postfix = "y";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfix2NoFail() {
		String referenceA = "okay";
		String postfix = "ay";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfPostfixNoFail() {
		String referenceA = "okay";
		String postfix = referenceA;
		{
			if(checker.isStringWithoutPostfix(this, referenceA, postfix))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & postfix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringWithoutPostfixTest.testStringNullWithNullPostfixFail: String 'referenceA'(null) does NOT have postfix(null).*

*StringWithoutPostfixTest.testStringNullWithEmptyPostfixFail: String 'referenceA'(null) does NOT have postfix().*

*StringWithoutPostfixTest.testStringNonEmptyWithNullPostfixFail: String 'referenceA'(okay) does NOT have postfix(null).*

*StringWithoutPostfixTest.testStringNonEmptyWithNonMatchingPostfixFailMessage: String 'referenceA'(okay) does NOT have postfix(xyz). addition info.*

*StringWithoutPostfixTest.testStringEmptyWithNullPostfixFail: String 'referenceA'() does NOT have postfix(null).*
