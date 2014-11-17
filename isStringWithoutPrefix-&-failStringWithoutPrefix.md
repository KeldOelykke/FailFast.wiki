[StringWithoutPrefixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutPrefixTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullPrefixFail() {
		String referenceA = null;
		String prefix = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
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
	public void testStringEmptyWithNullPrefixFail() {
		String referenceA = "";
		String prefix = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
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
	public void testStringNonEmptyWithNullPrefixFail() {
		String referenceA = "okay";
		String prefix = null;
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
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
	public void testStringNullWithEmptyPrefixFail() {
		String referenceA = null;
		String prefix = "";
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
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
	public void testStringEmptyWithEmptyPrefixNoFail() {
		String referenceA = "";
		String prefix = "";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptyPrefixFail() {
		String referenceA = "okay";
		String prefix = "";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingPrefixFailMessage() {
		String referenceA = "okay";
		String prefix = "xyz";
		try
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "addition info");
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
	public void testStringNonEmptyWithMatchingPrefixNoFail() {
		String referenceA = "okay";
		String prefix = "o";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPrefix2NoFail() {
		String referenceA = "okay";
		String prefix = "ok";
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfPrefixNoFail() {
		String referenceA = "okay";
		String prefix = referenceA;
		{
			if(checker.isStringWithoutPrefix(this, referenceA, prefix))
			{
				failer.failStringWithoutPrefix(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & prefix to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringWithoutPrefixTest.testStringNonEmptyWithNullPrefixFail: String 'referenceA'(okay) does NOT have prefix(null).*

*StringWithoutPrefixTest.testStringNullWithEmptyPrefixFail: String 'referenceA'(null) does NOT have prefix().*

*StringWithoutPrefixTest.testStringEmptyWithNullPrefixFail: String 'referenceA'() does NOT have prefix(null).*

*StringWithoutPrefixTest.testStringNullWithNullPrefixFail: String 'referenceA'(null) does NOT have prefix(null).*

*StringWithoutPrefixTest.testStringNonEmptyWithNonMatchingPrefixFailMessage: String 'referenceA'(okay) does NOT have prefix(xyz). addition info.*

