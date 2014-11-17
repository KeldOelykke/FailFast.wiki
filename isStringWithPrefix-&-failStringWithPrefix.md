[StringWithPrefixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithPrefixTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullPrefixNoFail() {
		String referenceA = null;
		String prefix = null;
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullPrefixNoFail() {
		String referenceA = "";
		String prefix = null;
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullPrefixNoFail() {
		String referenceA = "okay";
		String prefix = null;
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptyPrefixNoFail() {
		String referenceA = null;
		String prefix = "";
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptyPrefixFail() {
		String referenceA = "";
		String prefix = "";
		try
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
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
	public void testStringNonEmptyWithEmptyPrefixFail() {
		String referenceA = "okay";
		String prefix = "";
		try
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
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
	public void testStringNonEmptyWithNonMatchingPrefixNoFail() {
		String referenceA = "okay";
		String prefix = "xyz";
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String prefix = "o";
		try
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA");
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
	public void testStringNonEmptyWithMatchingPrefixFailMessage() {
		String referenceA = "okay";
		String prefix = "ok";
		try
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA", "Extra info goes here");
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
	public void testStringNonEmptyWithSelfPrefixFailMessage() {
		String referenceA = "okay";
		String prefix = referenceA;
		try
		{
			if(checker.isStringWithPrefix(this, referenceA, prefix))
			{
				failer.failStringWithPrefix(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*StringWithPrefixTest.testStringEmptyWithEmptyPrefixFail: String 'referenceA'() has prefix().*

*StringWithPrefixTest.testStringNonEmptyWithMatchingPrefixFailMessage: String 'referenceA'(okay) has prefix(ok). Extra info goes here.*

*StringWithPrefixTest.testStringNonEmptyWithMatchingPrefixFail: String 'referenceA'(okay) has prefix(o).*

*StringWithPrefixTest.testStringNonEmptyWithSelfPrefixFailMessage: String 'referenceA'(okay) has prefix(okay). Extra info goes here.*

*StringWithPrefixTest.testStringNonEmptyWithEmptyPrefixFail: String 'referenceA'(okay) has prefix().*

